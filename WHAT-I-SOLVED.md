# What I personally solved

[← Evidence portfolio home](README.md)

AI coding agents write CIPHER's code. This page shows the part that was **mine**: the moments when I found the cause, saw the pattern, or gave the direction that moved the problem to a solution. Each line links to a case that also says what the agents did.

## Problems where my insight led to the fix

| Problem | What I worked out or directed | Result |
|---|---|---|
| **The recovery kit was missing CIPHER's faces** | The working CIPHER already knows where every original is. Use it as the map, copy the real files instead of links, and test with the originals blocked | 1,155 of 1,155 files restored byte for byte. [DE-05](case-studies/DE-05-recovering-the-missing-faces.md) |
| **The security layer was blocking good work and losing real protection** | My 14 controls were sound. The implementation, with 139 rule items piled on top, was the fault | Weakened rebuild stopped; first repair live; second built and tested. [DE-07](case-studies/DE-07-rescuing-the-security-layer.md) |
| **Test runs kept failing on missing files, again and again** | Every feature owns complete files of its own, and that rule covers tests too. Copy, never link, and clean up afterwards | Same code: 23 failures and 3 errors before, 0 failed and 4,877 passed after; enforced automatically. [DE-09](case-studies/DE-09-complete-test-copies.md) |
| **The AI agents were patching in circles** | The cause was the pile of small rules, not a missing one. I sent them back to my approved security design | Unsupported limits loosened, security gates kept; desktop work continues. [DE-06](case-studies/DE-06-breaking-the-patching-loop.md) |
| **CIPHER kept interrupting itself** | The desk microphone was picking up other sound in the room | Confirmed for the speaker and the printer. [CE-08](case-studies/CE-08-microphone-interruption.md) |
| **A voice check rejected me in a silent room** | Nobody else was there, so the test itself had to be wrong. I asked for a control test using silence | The test was wrong and was corrected. [CE-10](case-studies/CE-10-invalid-biometric-check.md) |
| **A dashboard opened when I only wanted to talk about it** | Trigger words were overriding my meaning | CIPHER moved to understanding first. I accepted the change. [CE-23](case-studies/CE-23-intent-and-permissions.md) |
| **A desktop test gave a bad result** | I had been using the same Mac during the test, so the result was not valid | The test was repeated under controlled conditions. [CE-30](case-studies/CE-30-test-environment.md) |

## Releases and risks I stopped

| What I was told | What I decided | Case |
|---|---|---|
| The rebuild is ready: 4,696 tests passed | On hold. A safeguard had become weaker, and so had the tests for it. Those are two separate problems | [DE-01](case-studies/DE-01-rebuild-kept-on-hold.md) |
| A privacy fault was found | Treat it as an incident: contain it, keep the logs, check every outbound path, then fix it | [DE-02](case-studies/DE-02-privacy-incident.md) |
| The dashboard passed its tests | Rejected after I used it. The investigation then found invented numbers | [CE-18](case-studies/CE-18-fabricated-dashboard.md) |
| A shortcut needs broad access to the Mac | Declined. The feature can wait | [CE-01](case-studies/CE-01-least-privilege.md) |

## Faults the AI engineer admitted, and what I directed

| AI engineer, on record | Owner directed |
|---|---|
| "They built rules stricter than you specified, and those rules blocked your ordinary use." | Audit the implementation against my design and correct it |
| "I never tested that. That's my failure, not yours." | No guard or rule goes in until I know it and understand it |
| "My fixes patched around these instead of removing them." | No more mini rules. Stick to the design |
| "I wrote tests that couldn't fail on a leak." | Tests must fail if a secret leaks, regardless of wording |
| "That was my error... presenting unfinished work as done." | Correct the record and keep the release on hold |

Full record: [DE-08 Supervising AI engineering](case-studies/DE-08-supervising-ai-engineering.md).

## How I work

1. **I watch the real behavior**, not only the test result.
2. **I question the test** when the result makes no sense.
3. **I look for the pattern** when the same kind of fault returns.
4. **I stop the work** when patches pile up, and go back to the design.
5. **I ask for proof** that could fail, not only proof that passes.

These are the rules I set for the project: [engineering practices](ENGINEERING-PRACTICES.md).
