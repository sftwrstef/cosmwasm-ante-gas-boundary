# Unmetered CosmWasm Execution in `sudoWithGasLimit` AnteHandler
## Zero-Cost Validator Compute Exhaustion via Gas Accounting Boundary Failure

---

## Summary

This repository documents a security research finding in which CosmWasm
execution triggered via `sudoWithGasLimit` inside a custom AnteHandler
does not propagate consumed gas back to the parent gas meter. As a result,
an attacker can submit transactions that cause validators to perform
unbounded Wasm compute work while paying only a small, predictable fee
based on base account validation cost — not on actual execution cost.

The finding was identified through static analysis and confirmed with a Go
test that the author runs locally. That test is not published here; `poc/`
contains an outline of it. The finding was reported privately through a bug
bounty program and closed on asset-scope grounds. It is published here as
defensive security research.

---

## Why This Matters

Blockchain consensus security depends on the assumption that validators
are economically compensated for computation they perform. When a
transaction's fee is decoupled from the compute it triggers, two things
break:

1. **Resource asymmetry** — an attacker spends a fixed, minimal fee while 
   validators absorb arbitrary CPU and memory load.
2. **Network availability** — at scale, a sustained attack can degrade
   block production throughput or exhaust node resources, affecting liveness.

This class of bug — gas meter boundary failure — is well-understood in the
EVM context (EIP-150 was a direct response to similar issues). It is less
commonly analyzed in Cosmos SDK / CosmWasm environments.

---

## Root Cause

Inside the AnteHandler chain, the gas meter is managed via `CacheContext`.
When `sudoWithGasLimit` is called on a child context, it creates an
isolated gas meter scoped to that call. Gas consumed within that call is
tracked on the **child** meter. On success, the result is committed to
state, but the child meter's consumed gas is not added back to the
**parent** context's gas meter.

The parent context — whose gas is what actually determines transaction cost
and block gas accounting — therefore sees a fraction of the true compute
performed.

See [`docs/technical-writeup.md`](docs/technical-writeup.md) for full analysis.

---

## Impact Overview

| Dimension         | Detail                                                                 |
|-------------------|------------------------------------------------------------------------|
| Attack cost       | Base fee for a minimal valid transaction                               |
| Validator cost    | Full CosmWasm execution cost, including heavy contract instantiation   |
| Gas discrepancy   | 60,694 gas uncharged in the author's local test at [`ae5211a`](https://github.com/burnt-labs/abstract-account/commit/ae5211abb25784bd56980a527f110cf2b99578fd): 66,140 used by the contract call, 5,446 charged to the parent meter |
| Affected phase    | `CheckTx` (mempool admission) and `DeliverTx` (block execution)        |
| Privileged access | None required                                                          |
| On-chain state    | No persistent state corruption — pure liveness / DoS vector            |

---

## Repository Contents

```
cosmwasm-ante-gas-boundary/
├── README.md                    # This file
├── docs/
│   ├── technical-writeup.md     # Full root cause, impact, and remediation analysis
│   ├── timeline.md              # Disclosure timeline
│   └── disclosure-status.md    # Responsible disclosure statement
├── poc/
│   └── ante_dos_test.go         # Test outline (pseudocode, not runnable)
└── assets/
    └── architecture-notes.md   # Notes on CacheContext and gas meter design
```

---

## Code References

| Item                  | Value                                                                                                                                |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Affected component    | [`x/abstractaccount/ante.go`](https://github.com/burnt-labs/abstract-account/blob/main/x/abstractaccount/ante.go)                   |
| Affected repository   | [`burnt-labs/abstract-account`](https://github.com/burnt-labs/abstract-account)                                                     |
| Affected commit       | [`f37a9c9`](https://github.com/burnt-labs/abstract-account/commit/f37a9c9cd87adb776856a09f846c1e17fc5808fe) (2025-07-25)                                                 |
| Reproducibility       | Author's local Go test, rerun 2026-12-24 at [`ae5211a`](https://github.com/burnt-labs/abstract-account/commit/ae5211abb25784bd56980a527f110cf2b99578fd), where `ante.go` is identical to `f37a9c9`. Test not published; outline in `poc/` |

---

## Disclosure Status

- **2026-03-06 — Private report:** Finding was submitted privately through
  Immunefi before any public disclosure.
- **2026-03-06 — Triage result:** Submission was closed on asset-scope
  grounds. The technical finding was not disputed.
- **2026-03-08 — Public research:** Published here to support protocol teams,
  auditors, and the broader Cosmos/CosmWasm security community.
- **2026-03-31 — Upstream change:** `burnt-labs/abstract-account` added a
  parent-meter gas charge after a successful `sudoWithGasLimit` call
  ([`288466f`](https://github.com/burnt-labs/abstract-account/commit/288466f7de2e2a3b535860ae1759eb06011e2a9e)),
  first tagged in `v0.1.5`. The commit does not reference this research, and
  no connection is claimed.

See [`docs/disclosure-status.md`](docs/disclosure-status.md) for the full
statement.

---

## Future Variants / Related Research

- Similar boundary failures may exist in other `sudo*` call paths within
  the CosmWasm VM integration layer.
- The pattern is reproducible wherever a child `CacheContext` is used to
  gate metered execution without a post-call gas reconciliation step.
- IBC middleware and governance execution paths that invoke Wasm hooks
  may warrant similar analysis.

---

## Disclaimer

This repository is published for **defensive security research** purposes
only. Its intent is to assist protocol teams and auditors in identifying
and remediating gas accounting boundary failures in Cosmos SDK and
CosmWasm environments. No exploit tooling, attack automation, or offensive
payloads are included. Nothing in this repository should be used to
disrupt, degrade, or attack any live network.
