# Technical Write-Up: Unmetered CosmWasm Execution in `sudoWithGasLimit` AnteHandler

---

## Executive Summary

A gas accounting boundary failure exists in the AnteHandler logic that
invokes CosmWasm contracts via `sudoWithGasLimit`. The call executes inside
a child `CacheContext` whose gas meter is independent of the parent transaction
gas meter. Consumed gas from Wasm execution is never reconciled back to the
parent meter. The practical consequence is that a transaction's charged gas
reflects only the cost of base account validation, not the cost of the Wasm
computation it triggers. An attacker can exploit this to cause validators to
perform compute work at near-zero economic cost.

---

## Affected Component

- **Repository:** [`burnt-labs/abstract-account`](https://github.com/burnt-labs/abstract-account)
- **File:** [`x/abstractaccount/ante.go`](https://github.com/burnt-labs/abstract-account/blob/main/x/abstractaccount/ante.go)
- **Call site:** `sudoWithGasLimit` invocation within the abstract account ante decorator
- **VM:** CosmWasm (wasmd integration)
- **Runtime context:** Both `CheckTx` (mempool) and `DeliverTx` (block execution)

---

## Root Cause Analysis

The Cosmos SDK gas model works as follows:

1. Each transaction receives a gas limit set by the submitter.
2. The root context holds a `GasMeter` that tracks consumption against that limit.
3. AnteHandlers run sequentially and are expected to charge gas for work they trigger.

The failure point is the use of `CacheContext` within the ante decorator that
calls into CosmWasm:

```go
// Simplified representation of the vulnerable pattern
cacheCtx, commit := ctx.CacheContext()
cacheCtx = cacheCtx.WithGasMeter(sdk.NewGasMeter(gasLimit))

result, err := wasmKeeper.Sudo(cacheCtx, contractAddr, msg)
if err == nil {
    commit()
}
// ctx.GasMeter() is never updated with cacheCtx.GasMeter().GasConsumed()
```

`commit()` writes **state changes** from the child cache to the parent. It does
**not** propagate the child gas meter's consumed value back to the parent meter.
After `commit()` returns, `ctx.GasMeter().GasConsumed()` has not increased by
the amount of gas the Wasm call consumed.

---

## Vulnerable Logic — Step by Step

1. Transaction is submitted with a minimal gas limit (e.g., sufficient for
   `AccountKeeper.GetAccount` and signature verification).
2. The ante decorator invokes `sudoWithGasLimit`, which creates a child context
   with a separate gas meter capped at a configured limit.
3. The CosmWasm VM executes the sudo entrypoint, consuming gas proportional to
   contract complexity.
4. On success, the child context's state is committed to the parent.
5. The child gas meter's `GasConsumed()` value is discarded — it is not added
   to the parent meter.
6. The transaction is admitted. The fee charged corresponds to base account
   overhead, not to Wasm execution cost.

---

## Why the Gas Accounting Boundary Fails

The contract here is subtle. `CacheContext` provides **state isolation**, not
**resource isolation**. Its purpose is to allow tentative state writes that can
be rolled back on error. It was not designed to serve as a gas-limiting
primitive on its own.

When `sudoWithGasLimit` configures a bounded child meter and then calls into
the VM, any gas consumed inside the VM is metered against the child meter only.
The Cosmos SDK does not automatically aggregate child meter consumption into
the parent when `commit()` is called. That aggregation must be done explicitly
by the caller.

If the caller omits it — which this pattern does — the parent meter continues
to reflect only the work it directly observed, which is the ante decorator
overhead, not the Wasm workload.

---

## Why `CheckTx` Makes the Impact Worse

During `CheckTx`, the node evaluates whether to admit a transaction to the
mempool. It runs the full AnteHandler chain but does not execute message
handlers. This means:

- The vulnerability is fully exercisable at the mempool admission stage.
- An attacker can flood the mempool with transactions that each trigger
  expensive Wasm execution, without those transactions ever needing to be
  included in a block.
- Validators and full nodes performing `CheckTx` bear the compute cost.
- The attacker's fee exposure is the base fee for a valid, minimal transaction.

This is particularly significant because mempool-level DoS does not require
block inclusion and therefore bypasses block gas limit protections entirely.

---

## Step-by-Step Exploitation Model

1. **Identify the sudo entrypoint.** Determine which contract address and
   message type is invoked by the vulnerable ante decorator.
2. **Craft a minimal transaction.** Set gas limit just above the threshold
   needed for base account validation to pass. Include a triggering message
   type that causes the ante decorator to call `sudoWithGasLimit`.
3. **Set a low fee.** Because the actual Wasm gas is not charged to the
   sender, the fee required is minimal.
4. **Broadcast at volume.** Submit transactions at a rate that sustains
   high Wasm execution load on the target nodes.
5. **Observe impact.** Node CPU and memory utilization rise proportionally
   to contract complexity and transaction volume. Block production may slow
   or stall if nodes fall behind on `CheckTx` processing.

**No privileged access, governance participation, or compromised keys are
required.**

---

## Economic Asymmetry

The attack cost is bounded by the base fee and minimum gas price for a valid
transaction. The defender cost is bounded by the full CosmWasm execution cost
of the targeted contracts.

The Wasm execution gas is discarded from the parent meter rather than
reconciled. The uncharged amount grows with the gas consumed by the sudo call,
which scales with contract complexity toward the configured `sudoWithGasLimit`
cap (potentially in the range of millions of gas per transaction).

In the author's local test at [`ae5211a`](https://github.com/burnt-labs/abstract-account/commit/ae5211abb25784bd56980a527f110cf2b99578fd):

| Measurement                         | Gas    |
|-------------------------------------|--------|
| Used by the CosmWasm call           | 66,140 |
| Charged to the parent meter         | 5,446  |
| Difference (uncharged)              | 60,694 |

The test is not published in this repository. The larger numbers below are
illustrative, not measured.

At 2M gas per transaction with a mempool admission limit of, say, 10,000
concurrent transactions, an attacker can impose the equivalent of 20 billion
gas units of compute cost on validators while paying fees corresponding to
roughly 10,000 minimal transactions.

---

## Remediation

The fix is to propagate child gas meter consumption back to the parent meter
after the child context's execution completes:

```go
cacheCtx, commit := ctx.CacheContext()
childMeter := sdk.NewGasMeter(gasLimit)
cacheCtx = cacheCtx.WithGasMeter(childMeter)

result, err := wasmKeeper.Sudo(cacheCtx, contractAddr, msg)

// Always charge the parent meter, regardless of success or failure
ctx.GasMeter().ConsumeGas(childMeter.GasConsumed(), "sudo execution")

if err == nil {
    commit()
}
```

On 2026-03-31, upstream added a parent-meter charge after a successful call
([`288466f`](https://github.com/burnt-labs/abstract-account/commit/288466f7de2e2a3b535860ae1759eb06011e2a9e)).

Key points:

- Gas should be consumed on the parent meter **unconditionally** — even on
  the error path. Computation was performed either way.
- The parent meter's remaining gas should be validated before the child call
  if the intent is to enforce a per-call cap rather than a best-effort limit.
- All other ante decorators or middleware that invoke Wasm via child contexts
  should be audited for the same pattern.

---

## Key Takeaways

- `CacheContext` provides state isolation, not gas isolation. Gas consumed in
  a child context does not automatically flow back to the parent.
- Any code path that invokes metered work inside a `CacheContext` must
  explicitly reconcile gas consumption after the call.
- The `CheckTx` path is a particularly high-risk surface for this class of
  bug because it runs the AnteHandler chain without block gas limit protections.
- Audit priority should be given to all sudo-style call sites, IBC hooks, and
  governance execution paths that invoke the Wasm VM from within ante decorators.
