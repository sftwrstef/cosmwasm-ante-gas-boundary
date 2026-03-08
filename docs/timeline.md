# Disclosure Timeline

This document records the key dates and events in the disclosure lifecycle
of this finding.

---

## Timeline

| Date     | Event                                                                                       |
|----------|---------------------------------------------------------------------------------------------|
| 2026-03-05 | Initial vulnerability research conducted. Root cause identified via static analysis of `ante.go`. |
| 2026-03-05 | Reproduction test written and confirmed (`ante_dos_test.go`).                                     |
| 2026-03-06 | Private report submitted through bug bounty platform (Immunefi).                                  |
| 2026-03-06 | Triage result received. Submission closed on asset-scope grounds. Technical finding not disputed.  |
| 2026-03-08 | Decision made to publish as independent security research.                                         |
| 2026-03-08 | Repository published publicly.                                                                     |

---

## Notes

- The technical finding was not disputed at triage.
- The project team was notified of the closed submission by the bug bounty
  platform per standard platform procedure.
- No exploit tooling was shared at any point. Only root cause analysis and
  a reproduction test structured as a Go unit test were prepared.
- The affected repository is [`burnt-labs/xion`](https://github.com/burnt-labs/xion).
