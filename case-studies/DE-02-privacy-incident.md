# DE-02 | Treating a privacy fault as an incident

**Date:** December 12–13, 2026 (PST)  
**Status:** Fixed, live and owner-accepted on December 13, 2026  
**Case ID:** DE-02

## Situation
While a routing change was being prepared, the engineering work found that text from a private request could be carried along with the next ordinary question to a cloud AI service. The fault had been in the code since an early version.

## What I observed, reasoned, or decided
I ordered it handled as an incident rather than as a normal bug: contain the exposure first with controls that already existed, preserve the logs, check every path that sends anything out, and only then fix it, in one reviewed change. I also ruled that older saved items whose privacy status could not be verified must stay on the Mac.

Before the fix, I stopped the release and asked for the cause first:

> "Determine how personal and protected information enters the complete model request, including history, retrieved memory and derived responses. Report the root cause, existing mechanisms that can be reused, and the simplest effective correction." (December 12)

## What the engineering investigation established
The AI engineering agents reproduced the fault with made-up data. The logs keep no message text. The order of events makes it likely that some private text was sent, but the logs cannot prove which words.

## Recorded outcome
Containment was switched on with existing controls on December 12; it was partial, and the records say so. Six review rounds found problems that were fixed before a seventh passed the change. The full suite passed on the final build (4,775 passed, 0 failed; 4,776 passed in the release run), and so did the check against real services. The fix went live on December 13, 2026, and I accepted it the same day.

## Competencies this supports
Incident handling; containment before repair; evidence preservation; stating what the evidence cannot prove.

## Attribution and limitations
I did not find, reproduce or fix the fault; AI coding agents did. Anything already sent cannot be called back. The fix covers text sent to cloud AI models. A web search in the browser or a weather lookup during a private conversation still goes out; I decided to leave that as it is. This is not a claim about every way information can leave a computer.

## Evidence availability
My written instructions, the incident record and the test results are kept privately. No private content appears in them or here.

*Quotes on this page are from my recorded directions, shortened, with spelling and punctuation corrected.*

---
[← Evidence portfolio home](../README.md) · [Skills inventory](../SKILLS-INVENTORY.md) · [Evidence index](../EVIDENCE-INDEX.md)
