# Disclosure Timeline

This document records the key dates and events in the disclosure lifecycle
of this finding.

---

## Timeline

| Date     | Event                                                                                       |
|----------|---------------------------------------------------------------------------------------------|
| 2026-03-05 | Initial vulnerability research conducted. Root cause identified via static analysis of `ante.go`. |
| 2026-03-05 | Local reproduction test written and confirmed. The test is not published; `poc/ante_dos_test.go` is an outline. |
| 2026-03-06 | Private report submitted through bug bounty platform (Immunefi).                                  |
| 2026-03-06 | Triage result received. Submission closed on asset-scope grounds. Technical finding not disputed.  |
| 2026-03-08 | Decision made to publish as independent security research.                                         |
| 2026-03-08 | Repository published publicly.                                                                     |
| 2026-03-31 | Upstream added a parent-meter gas charge after a successful call ([`288466f`](https://github.com/burnt-labs/abstract-account/commit/288466f7de2e2a3b535860ae1759eb06011e2a9e)). The commit does not reference this research. |
| 2026-12-24 | Author reran the local test at [`ae5211a`](https://github.com/burnt-labs/abstract-account/commit/ae5211abb25784bd56980a527f110cf2b99578fd): 60,694 gas uncharged. |

---

## Notes

- The technical finding was not disputed at triage.
- The project team was notified of the closed submission by the bug bounty
  platform per standard platform procedure.
- No exploit tooling was shared at any point. Only root cause analysis and
  a reproduction test structured as a Go unit test were prepared.
- The affected code is in [`burnt-labs/abstract-account`](https://github.com/burnt-labs/abstract-account),
  a module used by [`burnt-labs/xion`](https://github.com/burnt-labs/xion).
