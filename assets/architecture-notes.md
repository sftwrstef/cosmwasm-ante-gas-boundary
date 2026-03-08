# Architecture Notes: CacheContext, Gas Meters, and Execution Boundaries

These notes document the design properties of the Cosmos SDK context and
gas metering system that are directly relevant to understanding the
vulnerability in this repository.

---

## CacheContext

`CacheContext` is a standard Cosmos SDK utility that forks the current
context into a parent and a child. The child context receives a write cache
that buffers any state changes made during execution. Those changes are
committed to the parent store only when `commit()` is explicitly called.

Key properties:

- State changes in the child are isolated until `commit()`.
- If `commit()` is not called (e.g., on error), state changes are discarded.
- The child context gets its own gas meter. **This meter is not the parent's
  meter.** It is a new meter, independently configured.
- `commit()` flushes state. It does not transfer gas accounting.

This distinction is the root of the vulnerability. `CacheContext` is a
**state isolation** mechanism, not a **resource isolation** mechanism.

---

## Parent vs. Child Gas Meter

When `sudoWithGasLimit` (or any similar function) creates a child context
with a bounded gas meter, two meters are active simultaneously:

```
Parent Context
└── GasMeter [tracks total transaction gas consumption]
    └── CacheContext (child)
        └── ChildGasMeter [tracks only this call's gas consumption]
```

Any gas consumed within the child context (e.g., Wasm VM execution,
storage reads) is recorded on `ChildGasMeter`. The parent meter sees none
of this work unless the caller explicitly propagates it.

After the child call completes, the correct pattern is:

```go
ctx.GasMeter().ConsumeGas(childCtx.GasMeter().GasConsumed(), "descriptor")
```

Omitting this line means the parent meter remains unchanged regardless of
how much compute the child performed.

---

## Why Failing to Propagate Gas Consumption Creates Undercharging

Transaction fees on Cosmos chains are calculated as:

```
fee = gas_used * gas_price
```

`gas_used` is determined by what the parent gas meter observed. If the
parent meter did not observe the Wasm execution cost (because it was
consumed on a child meter that was never reconciled), then:

- `gas_used` is understated.
- The fee collected is less than the compute actually performed.
- Validators and full nodes absorb uncompensated work.

This is not a rounding issue. The entire Wasm execution cost — potentially
millions of gas units per transaction — is silently discarded.

---

## Why Rejection Paths Can Still Be Dangerous

A common assumption is that if an AnteHandler decorator fails, no harm is
done because the transaction is rejected and no state is committed. This
assumption does not hold for compute cost.

Consider the following:

1. A decorator calls `sudoWithGasLimit`.
2. The Wasm VM runs and consumes significant compute.
3. The call fails (e.g., contract returns an error).
4. `commit()` is not called; state changes are discarded.
5. The decorator returns an error and the transaction is rejected.

In this scenario, the **Wasm compute was still performed**. The CPU cycles
and memory were consumed by the node. The gas consumed on the child meter
was real work. Yet:

- The parent meter was not updated (no propagation occurred).
- No fee was charged for the actual compute.
- No state was committed (so the failure appears "clean").

This makes the rejection path as dangerous as the success path, because an
attacker can force expensive Wasm execution on every rejected transaction
at the same near-zero cost as successful ones. In `CheckTx` context, where
all transactions are effectively rejected (not included in a block), this
is the dominant attack path.
