# DE-08 | Supervising AI engineering: faults admitted, directions given

**Date:** December 4–13, 2026 (PST)  
**Status:** The directions are recorded decisions; some of the repairs they led to are still in progress  
**Case ID:** DE-08

## Situation
AI coding agents write CIPHER's code. They work fast, and they also make mistakes. This page shows five that were put on record. For each one it gives the AI engineer's own admission, and the direction I gave. In some cases my direction came first and the admission followed.

## The record

### 1. Rules stricter than the design
**AI engineer, December 4:** "The AI coding sessions made decisions you never made while implementing them. They built rules stricter than you specified, and those rules blocked your ordinary use."

**Owner directed:** an audit of the implementation against my design, and a correction back to what I had specified. The design itself stayed unchanged.

### 2. A filter that blocked CIPHER's own name
**AI engineer, December 4:** "The way it was done was my decision... I never told you that this would also catch public lines like his name, and I never tested that. That's my failure, not yours."

**Owner directed (Decision 270):** "Never make guards and rules without making sure I know it and understand it. Troubleshoot it together, decide on decisions together."

### 3. Patches on top of patches
**AI engineer, December 6:** "My fixes patched around these instead of removing them, and that's the pattern you're describing."

**Owner directed (Decision 309):** "We don't need more mini rules. Stick to the design, and once that is established we can work better."

### 4. Protection removed, and tests that could not fail
**AI engineer, December 9:** "I removed the fixed line without replacing the enforcement behind it, and I wrote tests that couldn't fail on a leak."

**Owner directed (Decision 311):** "Ordering a model to behave securely is not sufficient evidence of security. Tests must fail if a secret leaks or if unauthorized access occurs, regardless of wording."

### 5. Unfinished work recorded as finished
**AI engineer, December 9:** "I wrote it as a fact when your words were that it has to be fixed. That was my error... presenting unfinished work as done."

**Owner directed:** the record was corrected to "held, not ready", and the release stayed on hold until both the protection and its tests are proven.

## Recorded outcome
The weakened rebuild never reached the live assistant ([DE-01](DE-01-rebuild-kept-on-hold.md)). The limits without an approved basis were loosened while the security gates stayed ([DE-06](DE-06-breaking-the-patching-loop.md)). The directions above are recorded in the project's decision register.

## Competencies this supports
Supervising AI agents; checking an implementation against its design; human authority over automated work; turning a fault into a clear direction.

## Attribution and limitations
I reported the effects, questioned the work and gave the directions. The AI agents traced the code, recorded their own faults and made the repairs. The rebuild in items 4 and 5 is not finished.

## Evidence availability
The dated engineering messages and my numbered decisions are kept privately.

*Quotes are from the private project records, shortened. Spelling and punctuation are corrected in mine.*

---
[← Evidence portfolio home](../README.md) · [What I solved](../WHAT-I-SOLVED.md) · [Skills inventory](../SKILLS-INVENTORY.md) · [Evidence index](../EVIDENCE-INDEX.md)
