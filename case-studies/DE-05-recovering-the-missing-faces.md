# DE-05 | Recovering the missing faces: the recovery direction I gave

**Date:** December 7–9, 2026 (PST)  
**Status:** Solved; the repaired backup tools went live on December 9, 2026  
**Case ID:** DE-05

## Situation
CIPHER's recovery kit must be able to rebuild CIPHER if my Mac is lost. On December 7, a restore test by the AI engineer showed that the newest kits did not contain CIPHER's face pictures. The kits still passed their own check, because that check looked only at what was on the kit's list. The engineer traced the cause: the running copy held links to the pictures, and the backup skipped links.

## What I observed, reasoned, or decided
I gave the corrective direction: **the working CIPHER already knows where every approved original is, so use it as the map.** My instructions were to:

1. collect the real files, not links that point to them;
2. compare every copy with its original, byte for byte;
3. change, resize or regenerate nothing;
4. make a backup or a recovery fail if any required file is missing or damaged;
5. prove the restore with the original folders blocked, so the kit could not borrow from them.

In my words:

> "Use working CIPHER to locate the approved originals. Copy the actual files from my Mac and verify them byte for byte. Do not regenerate, resize, replace, or modify any approved asset. Verify restoration with access to the original folders blocked."

I also ruled that a damaged or unproven backup must be kept, never cleaned up automatically.

The next day, when another test copy was missing the same face and eye files, I recognized the same kind of problem. I also pointed out the difference: a test copy may link to the originals, but a recovery kit must carry the real files.

> "The kit must carry the actual files so it can restore CIPHER even if the originals are gone." (December 8)

## What the engineering investigation established
From my direction, the AI engineer built one list of every required file, shared by testing, release, backup and recovery. It then repeated the restore with the original folders blocked.

## Recorded outcome
**1,155 of 1,155 required files were restored byte for byte with the originals blocked.** The release candidate passed 4,348 tests with 0 failures. On December 8 I started a restored copy under a second account on my Mac: the face worked, and it heard me and answered. The repaired tools went live on December 9 after my approval.

## Competencies this supports
Corrective direction; backup and recovery; data integrity; designing a test that cannot pass by accident; recognizing a repeated pattern.

## Attribution and limitations
The engineering report credits the troubleshooting insight and the corrective direction to me. The AI engineer found the missing files and the skipped links, wrote the code and ran the checks. The restored copy was slow to answer, and its memory after a restart was not checked. A restore on a separate Mac has not been tested, so full recovery is not proven yet.

## Evidence availability
My written instructions and the dated engineering report are kept privately. No screenshots are included.

*Quotes on this page are from my recorded directions, shortened, with spelling and punctuation corrected.*

---
[← Evidence portfolio home](../README.md) · [What I solved](../WHAT-I-SOLVED.md) · [Skills inventory](../SKILLS-INVENTORY.md) · [Evidence index](../EVIDENCE-INDEX.md)
