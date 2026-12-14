# DE-06 | Breaking a patching loop and removing the micro-rules

**Date:** December 4–8, 2026 (PST)  
**Status:** Direction set; first corrections live since December 8, 2026; desktop control work continues  
**Case ID:** DE-06

## Situation
CIPHER kept asking for confirmation during ordinary desktop tasks, such as saving a document. Each report led the AI coding agents to add another small rule or patch, and new problems followed.

## What I observed, reasoned, or decided
I stopped the work and named the pattern:

> "Avoid non-stop patching and creating more bugs later. Avoid creating new rules one after another to fix what is not even supposed to be broken." (December 6)

The problem was not one more missing rule. **The problem was the pile of patches and added restrictions, which went beyond the security design I had approved.**

I pointed the agents back to my own requirement for the least restrictive control that works (SR-16):

- ordinary tasks that I ask for run without extra prompts;
- existing gates stay for consequential actions, such as sending, deleting and buying;
- routine security checks happen in the background.

I was explicit that security must not be loosened:

> "I do not want my security loosened. I want faithful implementation of the security architecture [I've] already approved." (December 6)

I had already set the rule for new restrictions:

> "Never make guards and rules without making sure I know it and understand it. Troubleshoot it together, decide on decisions together." (December 4)

## What the engineering investigation established
The engineer recorded that its fixes had patched around the extra prompts instead of removing them. On December 8 I made the principle a standing decision for the whole project. The agents made one record of everything that limits CIPHER and traced each limit to its authority. Some limits, such as caps on the length of replies and files, had no approved basis.

## Recorded outcome
The limits without an approved basis were loosened, ordinary folders opened on my request, and the approved security gates were kept. The release passed 4,268 tests with 0 failures and the check against real services, and went live on December 8. A release check for newly added restrictions was part of the same work.

## Competencies this supports
Root-cause analysis of a process; applying a security requirement in proportion; separating a control from an obstacle; stopping unproductive work.

## Attribution and limitations
The diagnosis of the loop and the direction are mine. AI coding agents made the record, traced the limits and wrote the code. The extra prompts in desktop tasks are separate work that is not finished, and desktop help still does not work reliably in every application.

## Evidence availability
My dated messages, the decision records and the engineering report are kept privately. No screenshots are included.

*Quotes on this page are from my recorded directions, shortened, with spelling and punctuation corrected.*

---
[← Evidence portfolio home](../README.md) · [What I solved](../WHAT-I-SOLVED.md) · [Skills inventory](../SKILLS-INVENTORY.md) · [Evidence index](../EVIDENCE-INDEX.md)
