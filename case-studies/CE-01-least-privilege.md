# CE-01 | Declining an overly broad OS permission

**Date:** September 27, 2026 (PDT)  
**Status:** Approved public case narrative; based on recorded historical evidence  
**Case ID:** CE-01

## Situation
A convenience hotkey would have required granting macOS Accessibility to Terminal/Python.

## What I observed, reasoned, or decided
I rejected the broad permission because it applied to a scripting runtime rather than being confined to CIPHER, and deferred the feature until a more narrowly scoped signed application could support it.

## What the engineering investigation established
Claude deferred the hotkey and implemented alternate controls in the menu-bar panel. The P1-03 milestone recorded this as an owner decision.

## Recorded outcome
The milestone passed with the high-risk grant deferred.

## Competencies this supports
Least privilege; understanding permission scope; choosing security over convenience.

## Attribution and limitations
This is a concrete permission decision, not a formal threat model or proof of implementing macOS security controls.

## Evidence availability
The private career evidence register links the original owner observation to a contemporaneous engineering finding or report. No public screenshots are included in this edition.

---
[← Evidence portfolio home](../README.md) · [Skills inventory](../SKILLS-INVENTORY.md) · [Evidence index](../EVIDENCE-INDEX.md)
