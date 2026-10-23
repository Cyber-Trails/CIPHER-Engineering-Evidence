# CE-10 | When the validation test was wrong

**Date:** September 29, 2026 (PDT)  
**Status:** Approved public case narrative; based on recorded historical evidence  
**Case ID:** CE-10

## Situation
Enrollment rejected the owner’s voice based on an implausible similarity check.

## What I observed, reasoned, or decided
I noticed the room was silent and no other app or person was present. I reasoned that the supposed contamination could be coming from CIPHER’s pipeline and challenged the test itself. I asked for a negative control based on silence and for measurements taken only from genuine speech.

## What the engineering investigation established
Claude re-measured the pipeline and found that short residue fragments of 0.3–0.6 seconds had produced a false similarity score of 0.91. The validation calculation was changed to use sufficiently long real speech segments, among other corrections.

## Recorded outcome
Enrollment succeeded in the recorded milestone. Short-utterance voice locking remained unreliable and was kept in shadow mode.

## Competencies this supports
Controlled-condition reasoning; testing assumptions; negative-control thinking; security-control validation.

## Attribution and limitations
My quiet-room observation is direct evidence; the detailed echo-cancellation hypothesis was in a potentially co-drafted directive. I did not implement or independently verify the algorithm.

## Evidence availability
The private career evidence register links the original owner observation to a contemporaneous engineering finding or report. No public screenshots are included in this edition.

---
[← Evidence portfolio home](../README.md) · [Skills inventory](../SKILLS-INVENTORY.md) · [Evidence index](../EVIDENCE-INDEX.md)
