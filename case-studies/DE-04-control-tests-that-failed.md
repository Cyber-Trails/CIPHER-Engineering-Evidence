# DE-04 | Testing my own security controls: 29 tests, 7 findings, one repair

**Date:** December 13, 2026 (PST)  
**Status:** Repair built and tested; waiting for release approval (open until then)  
**Case ID:** DE-04

## Situation
CIPHER's security controls had been written down and partly tested. Several situations had never been tested at all, such as an emergency stop in the middle of a long job. A passing release did not cover them.

## What I observed, reasoned, or decided
> "Keep all outstanding security verification requirements on the closure checklist. Do not mark partially verified controls as closed." (December 7)

I put security testing ahead of new features. The untested control cases were tested before more was built on top of them.

## What the engineering investigation established
The AI engineering agents wrote 29 tests and ran them on a separate copy of the live version. **20 passed and 9 failed.** Sending, clicking and typing were stand-ins, so nothing real was sent.

| Gap found | Control | On the live assistant | In the tested repair |
|---|---|---|---|
| An emergency stop may not end a job that is in the middle of a long step | C-13 | **Open** | Closed |
| An emergency stop does not cancel a job that is waiting for my yes | C-13, C-07 | **Open** | Closed |
| A send that reports failure can be tried a second way after one yes | C-09 | **Open** | Closed |
| A very long job is cut short without saying so | C-09 | **Open** | Closed in the job engine; the AI model may still shorten a plan |
| A send can be called successful although nothing checked it | C-11 | **Open** | Partly closed |
| A missing owner record causes a crash instead of a clean refusal; nothing is allowed through | C-02 | **Open** | Closed |
| One policy check accepts an unknown name for read-only work; no live feature uses it | C-01, C-08 | **Open** | Open |

**The approval gap.** An earlier test, on December 2, found that the details of an everyday action could change after my yes. Since December 6 the live code refuses changed details. In the December 13 tests, changed details in a multi-step job were asked again. The details are still not part of the signed approval record, so I do not call this gap closed.

## What passed
Among the 20 passes: an emergency stop in a short step, six forbidden commands blocked before they started, one yes used only once, an approval that expires, and edits, deletions and swaps all detected in a copy of the evidence log. Records cut off the end need a second, separate check.

## Recorded outcome
A repair was built on December 13. Its full suite passed (4,829 passed, 0 failed), and so did the check against real services. Two of its earlier versions were refused by independent review before the code was judged ready. **It is waiting for my approval and is not live, so the gaps above are open today.**

## Competencies this supports
Testing controls instead of trusting them; reporting failures; keeping "repaired" separate from "live".

## Attribution and limitations
AI coding agents wrote and ran the tests and built the repair. The direction and the release decision are mine. The tests used stand-ins for real apps, and no outside party has checked them. How the gaps could be triggered is left out.

## Evidence availability
The test report, the repair report and the review records are kept privately. No screenshots are included.

*Quotes on this page are from my recorded directions, shortened, with spelling and punctuation corrected.*

---
[← Evidence portfolio home](../README.md) · [Skills inventory](../SKILLS-INVENTORY.md) · [Evidence index](../EVIDENCE-INDEX.md)
