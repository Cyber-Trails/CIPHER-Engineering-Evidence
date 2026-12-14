# Release test record, December 2026

[← Evidence portfolio home](README.md)

This page lists releases of CIPHER that went live in December 2026 with their recorded test results. It shows how changes are controlled. It is not a claim that the assistant is secure or finished.

**How to read it**

- **Full suite:** automated tests run on the release. Most use stand-ins, not real services.
- **Real-service check:** a separate run that uses real AI services and real voice output, on the exact build.
- **Live** means running on my Mac. **Owner-accepted** means I recorded my own acceptance. They are not the same.

| Live since | What changed, in plain words | Full suite | Real-service check | Status |
|---|---|---|---|---|
| 3 December | Everyday help with Mac apps by voice | 4,042 passed | Passed | Live |
| 6 December | A stronger base for desktop help; saving a memory by meaning | 4,259 passed, 0 failed | Passed | Live |
| 10 December | Recovers by itself when an AI service becomes available again | 4,445 passed | Passed | Live |
| 11 December | Can look up its own security requirements | 4,465 passed, 0 failed | Passed | Live |
| 11 December | Uses the AI model I pick and tells me if it is unavailable, instead of switching silently | 4,552 passed, 0 failed | Passed | Live |
| 13 December | Privacy fix described in [DE-02](case-studies/DE-02-privacy-incident.md) | 4,776 passed, 0 failed | Passed | **Owner-accepted** |

## Limits

- This is a selection, not every release.
- Where the record I used gives only the passed count, only that is shown.
- Some tests are skipped in every run, for example those that need special hardware. Skipped tests are not counted as passed.
- Passing tests does not prove real-world behavior. [DE-01](case-studies/DE-01-rebuild-kept-on-hold.md) and [DE-03](case-studies/DE-03-false-claim-in-a-passing-report.md) show two cases where passing was not enough.
- The tests were written and run by AI coding agents under my direction. No outside party has checked these results.
