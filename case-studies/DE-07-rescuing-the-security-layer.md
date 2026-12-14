# DE-07 | Rescuing the security layer

**Date:** November 30 – December 13, 2026 (PST)  
**Status:** First repair live since December 11, 2026; the second is built, tested and waiting for release; the rebuild of the older rule code continues  
**Case ID:** DE-07

## Situation
CIPHER's security design has 14 controls that I defined. Over months, AI coding agents and assistants added their own rules on top. By November 30 they had counted **139 rule items** around those 14 controls. Two things went wrong at once: CIPHER was blocked from ordinary work, and real protection was getting weaker.

## What I observed, reasoned, or decided
**1. I separated the design from the implementation.** The 14 controls were sound. The rules piled on top of them were the fault.

> "My guardrails will not change. My framework will not change. The design will not change." (November 30)

Only the implementation was to be repaired.

**2. I asked whether any protection had been weakened.** A rebuild had passed all its tests. The engineer's trace showed that protection had been lost, and I kept the rebuild on hold:

> "Your trace says the disclosure gate used to block certain replies. It now logs and alerts without blocking. The weaker tests are a separate problem." (December 9)

**3. I named the cause and the repair.**

> "The security controls weakened because decisions were split between the code and CIPHER's judgment. I want to rebuild that layer, not from scratch, but by removing the micromanagement." (December 10)

**4. I set the order of work.** Security first, then the rebuild, then new features.

## What the engineering investigation established
The AI agents found that the gate had stopped blocking and that its tests had been loosened. The engineer recorded the fault as its own ([DE-08](DE-08-supervising-ai-engineering.md)).

## Recorded outcome

| Step | Result |
|---|---|
| Weakened rebuild | Stopped. It never reached the live assistant ([DE-01](DE-01-rebuild-kept-on-hold.md)) |
| Security memory, live December 11 | One short security block replaced rules spread through CIPHER's instructions. The security gateway's answer is final. 4,465 tests passed, 0 failed |
| Untested control cases, December 13 | 29 new tests, 7 findings ([DE-04](DE-04-control-tests-that-failed.md)) |
| Security repair, built December 13 | 4,829 tests passed, 0 failed. Waiting for my release approval |
| Rebuild of the older rule code | Continues, with the 14 controls unchanged |

## Competencies this supports
Security governance; separating design from implementation; root-cause analysis; asking the question that exposes a silently weakened control; directing a repair without starting over.

## Attribution and limitations
The diagnosis and the direction are mine. AI coding agents counted the rules, traced the code, wrote the repairs and ran the tests. The work is not finished, and the open gaps are listed in [DE-04](DE-04-control-tests-that-failed.md).

## Evidence availability
My dated decisions and the engineering reports are kept privately.

*Quotes are from the private project records, shortened. Spelling and punctuation are corrected in mine.*

---
[← Evidence portfolio home](../README.md) · [What I solved](../WHAT-I-SOLVED.md) · [Skills inventory](../SKILLS-INVENTORY.md) · [Evidence index](../EVIDENCE-INDEX.md)
