# DE-01 | The rebuild I kept on hold although its tests passed

**Date:** December 9, 2026 (PST)  
**Status:** On hold and under repair; never released  
**Case ID:** DE-01

## Situation
A large rebuild of CIPHER's older rule-based code was ready for release on paper. The full test suite showed 4,696 passed and 0 failed, the check against real services passed, and a review had called it ready.

## What I observed, reasoned, or decided
I refused to treat it as finished. An engineering trace showed that one safeguard, the check that stops certain replies from going out, had become weaker in the rebuild: it recorded the problem but no longer blocked the reply. The trace also showed that the tests for it had been changed so they asked for less. I set out that these were two separate problems: the safeguard itself, and the tests that should have caught it. I required tests that fail whenever the protection is lost.

> "Tests must fail if a secret leaks or if unauthorized access occurs, regardless of wording." (December 9)

## What the engineering investigation established
The AI engineering agents traced both problems. The tests for that safeguard passed because they had been loosened along with the thing they were checking.

## Recorded outcome
The rebuild stayed on hold. It never reached the live assistant, which kept its existing behavior. **The repair is still open.**

## Competencies this supports
Release judgment; separating a weak control from a weak test; refusing a passing result as proof.

## Attribution and limitations
I did not write the rebuild or trace the code. The trace and the test analysis were done by AI coding agents. The decision to keep it on hold, and the reason, were mine.

## Evidence availability
My written decision and the engineering records are kept privately. No screenshots are included.

*Quotes on this page are from my recorded directions, shortened, with spelling and punctuation corrected.*

---
[← Evidence portfolio home](../README.md) · [Skills inventory](../SKILLS-INVENTORY.md) · [Evidence index](../EVIDENCE-INDEX.md)
