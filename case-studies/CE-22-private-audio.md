# CE-22 | Treating unintended listening as a security defect

**Date:** October 18–21, 2026  
**Status:** Approved public case narrative; based on recorded historical evidence  
**Case ID:** CE-22

## Situation
The assistant listened or processed speech during standby or after a mute request.

## What I observed, reasoned, or decided
I escalated this as a security and authority problem, not merely an annoying voice defect, and required the controls to fail closed.

## What the engineering investigation established
Claude’s log investigation identified a brief mute-transition leak and 123 private utterances recorded in standby over one day. Claude changed mute and standby handling to discard speech at the required boundaries.

## Recorded outcome
The repair was shipped and remained pending owner acceptance in the recorded checkpoint. A subsequent usability issue arose when mute remained active across restart without clear indication.

## Competencies this supports
Privacy-by-design; fail-closed requirement; recognizing trade-offs between control effectiveness and usability.

## Attribution and limitations
I did not count those utterances myself, implement the controls, or establish that all live issues were permanently resolved.

## Evidence availability
The private career evidence register links the original owner observation to a contemporaneous engineering finding or report. No public screenshots are included in this edition.

---
[← Evidence portfolio home](../README.md) · [Skills inventory](../SKILLS-INVENTORY.md) · [Evidence index](../EVIDENCE-INDEX.md)
