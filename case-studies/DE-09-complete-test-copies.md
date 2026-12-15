# DE-09 | Ending a cycle of false test failures: every test copy gets complete files of its own

**Date:** December 15, 2026 (PST)  
**Status:** Fix in place and enforced; "solved for good" waits for the next full test runs  
**Case ID:** DE-09

**My role:** I named the cause and set the rule; Claude Code, my AI engineering partner, built it and ran the tests under my direction.

## The problem
Every change to CIPHER is tested in its own separate copy before it can go near the live system. Again and again, the full test suite in those copies reported failures that had nothing to do with the change: tests for CIPHER's face, eyes and voice could not find their image and model files. Each time, the agents relinked files and ran the 16-minute suite again. Several terminals did this at the same time, and my Mac froze for seconds at a time.

## What I saw
My first instruction had been to link test copies to the original files. That worked once, then kept breaking. Links go stale, and a test can even write back into the originals. I had already decided that every working feature must own complete files of its own, with nothing borrowed. I had not realised that tests needed the same rule. On 15 December I said it plainly: no copy may be missing anything; copy, don't link; and clean up after the tests.

## The fix
1. **Complete copies.** A setup step gives every test copy full, independent copies of everything it needs. The list is worked out fresh each time, so new files are never missed. Private files, such as keys and personal records, are never copied.
2. **Enforced, not remembered.** An automatic check refuses a full test run in a copy that was not set up, and gives the one command to fix it. It also allows only one full test run at a time on the Mac.
3. **Clean up.** Test copies whose work is already live are removed. Their history stays saved.

## The evidence
![Before and after](../approved-evidence/test-copies-2026-12-15/FIGURE_before_after.png)

- **Before:** the same code version in a copy made the old way: 23 failed, 3 errors, 4,828 passed. Every failure was a missing file ([EVIDENCE 1](../approved-evidence/test-copies-2026-12-15/EVIDENCE_1_before.txt)).
- **After:** a complete copy of the same version: **0 failed, 4,877 passed** ([EVIDENCE 2](../approved-evidence/test-copies-2026-12-15/EVIDENCE_2_after.txt)).
- **Enforcement:** the automatic check refused a full run in a copy that was not set up ([EVIDENCE 3](../approved-evidence/test-copies-2026-12-15/EVIDENCE_3_setup_and_stop.txt)).
- **Clean-up:** 7 finished test copies were removed.
- **Second terminal:** within minutes, another engineering terminal set up its own copy with the new step.

## Limits
This is proven on the day it was built. I will call it solved for good after the next full test runs pass in new copies without a missing-file failure. The check stops full test runs started by the AI agents; a run I start by hand is not checked.

## What I learned
A rule I gave for features applies to everything that touches them, tests included. When a fix keeps coming back, the cause is still there. Fix it once, then make it automatic.

[← Evidence portfolio home](../README.md) · [What I solved](../WHAT-I-SOLVED.md) · [Skills inventory](../SKILLS-INVENTORY.md) · [Evidence index](../EVIDENCE-INDEX.md)
