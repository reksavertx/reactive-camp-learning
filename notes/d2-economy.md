### Q1. How is the fee for one `react()` calculated?
```text
Fee formula
-----------
    fee = p_base × C × (g_used + K)

where
    p_base  = max(tx.gasprice, block.basefee)   // base gas price for this tx
    C       = _gasPriceCoeffPer1000 / 1000       // pricing coefficient
    g_used  = gas actually consumed during execution
    K       = _extraGas                         // fixed gas surcharge

Queried on Lasna (chain 5318007), system contract 0x8888888888888888888888888888888888888888:

    $ cast call 0x8888888888888888888888888888888888888888 "_gasPriceCoeffPer1000()(uint256)" --rpc-url https://lasna-rpc.rnk.dev/
    1000

    $ cast call 0x8888888888888888888888888888888888888888 "_extraGas()(uint256)" --rpc-url https://lasna-rpc.rnk.dev/
    100000

    $ cast call 0x8888888888888888888888888888888888888888 "_maxChargeGas()(uint256)" --rpc-url https://lasna-rpc.rnk.dev/
    50000

So on Lasna right now: C = 1000/1000 = 1.0 and K = 100,000 gas, giving
    fee = p_base × 1.0 × (g_used + 100_000).

Key points
----------
- The fee is charged in the SAME transaction as the execution it pays for, and goes to
  tx.origin — the validator that posted the reactive transaction. Fees do not accumulate
  in the system contract.
- _maxChargeGas does NOT enter the fee formula. It only caps the gas budget available for
  settling payment (the pay() call).
- Reactive transactions have a hard gas cap of 900,000 units.
- All three parameters are owner-configurable, so they must be queried rather than assumed.
```

---

### Q2. What are `balance`, `reserves`, and `debt`? Why does any amount of debt stop execution?


```text
The three numbers
-----------------
balance  — held by the contract itself. Funds the contract can spend. A direct transfer
           raises balance without creating reserves or settling debt.

reserves — held by the SYSTEM CONTRACT (or the callback proxy on a destination chain).
           Pre-paid credit for fees. Charges consume reserves BEFORE any debt accrues.
           Reserves can only ever be spent on fees.

debt     — held by the SYSTEM CONTRACT. Fees owed but not yet paid.

Because charges draw on reserves first, and deposits clear debt before adding reserves,
a contract never holds both reserves and debt at the same time.

Queried on Lasna:
    $ cast call 0x8888...8888 "debt(address)(uint256)"    <contract> --rpc-url https://lasna-rpc.rnk.dev/
    $ cast call 0x8888...8888 "reserves(address)(uint256)" <contract> --rpc-url https://lasna-rpc.rnk.dev/
    $ cast balance <contract> --rpc-url https://lasna-rpc.rnk.dev/ -e

Why any debt stops execution
----------------------------
Every reactive transaction runs through trigger(), which performs six steps in order.
The DEBT CHECK COMES FIRST — before any gas is spent.

    if (debt > 0) -> the system contract simply does not call react().

Consequences:
- The contract goes QUIET rather than failing loudly. There is no error, no revert, no
  log — events just stop being delivered.
- Reactscan shows the contract as "inactive" and the debt figure turns red.
- When debt rises above zero the system emits BlacklistContract and the network stops
  serving it. When a deposit or payment brings debt back to zero, WhitelistContract is
  emitted and service resumes.
- A contract that settles through pay() inside the same transaction as the charge is
  never blacklisted at all.

The same rule applies to the destination side: a callback contract in debt receives
nothing (the callback proxy reverts with InDebt before attempting delivery).

Recovery: depositTo() settles debt first, then adds the remainder to reserves, and works
on any contract without its cooperation.
```

---

### Q3. If `react()` reverts, is it still charged? What does that mean for my contract design?


```text
Yes — a reverting react() is charged in full.

The system contract catches the revert, logs it as a ReactiveContractReverted event,
and proceeds to step 5 (the charge) regardless. Gas burned is gas paid. There is no
refund. The same applies on the destination side: a failing callback emits
CallbackFailure and is still billed.

The only exception is a callback addressed to an account that holds no code — that is
rejected before any charge applies.

What this means for contract design
----------------------------------
1. NEVER use revert/require as a filter for unwanted logs. Let non-matching logs fall
   through instead:

       function react(LogRecord memory log_) external onlySystem {
           if (log_.topic0 == _topic0 && log_.opCode == 3) {
               // handle it
           }
           // everything else falls through at no extra cost
       }

   Using `return` instead of `revert` is the correct pattern.

2. A contract that reverts on every notification keeps paying until it exhausts its
   funds and goes inactive. This is a slow, silent drain.

3. Validate input and return early; only revert on genuinely impossible states.

4. Budget for the 900,000 gas cap on reactive transactions — a react() that runs out of
   gas fails, and you still pay for it.

5. Keep a funding buffer and monitor debt. A one-line check:
       cast call 0x8888...8888 'debt(address)(uint256)' <contract> --rpc-url https://lasna-rpc.rnk.dev/
```

