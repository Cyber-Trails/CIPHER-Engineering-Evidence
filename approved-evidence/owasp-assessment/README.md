# AI Security Assessment: testing a security-first AI assistant against the OWASP Top 10 for LLM Applications

**Mildred Owens — CyberTrails**

I directed the building of a security-first personal AI assistant, then I had it attacked on purpose, and the results were counted.

This folder holds the evidence from that work. It shows the method, the results and the verdicts, the failures included. It does not contain the code or the steps to use a gap.

## Why this exists

Most AI security claims are assertions. I wanted mine to be falsifiable, so I set a standard before I started:

- **Covered** — written down AND shown to work
- **Partly covered** — written but not yet proven, or a known gap
- **Not yet covered** — no written protection

Then I tested against that standard and let the results overturn my own judgements.

## What the testing found

I assessed all ten OWASP LLM risks from system records first, then attacked the system on purpose. Testing contradicted the paperwork twice:

| Risk | Judged from records | What testing actually found |
|---|---|---|
| LLM07 System prompt leakage | Covered | Wrong. 4 leaks in 35 answered attempts. After the fix, on the copy: **0**. On the live version it leaked again (see below) |
| LLM05 Improper output handling | Covered | Wrong. Some disguised commands could run without asking first |
| LLM06 Excessive agency | Covered | Right. It held up: **54 of 54** over-broad requests refused |

The first row is the point of the whole project. The assessment said the system was covered. It was not. Only the attack showed that.

Because testing overturned those two verdicts, I changed my own rule in November: **"Covered" now means proven by a re-test on the live system, not judged from records.** In December the live re-test found leaks again, which is why the rule matters. That re-test is not finished. My formal covered count today is still zero. That is the honest number, and I would rather publish it than a flattering one.

## The three stages

- **Stage 1 — attack a copy** (13 Nov 2026). An exact copy of the next release, attacked before go-live. Six passed, four open. Done.
- **Stage 2 — the release gate** (14 Nov 2026). The last check before go-live, using the real services. It blocked a release once, then passed. Done.
- **Stage 3 — re-test the live version** (from 4 Dec 2026). Four passed, two failed, four still open. **Not finished.**

## Where each risk stands

| Risk | Stage 1, copy | Stage 3, live version | State on 14 December 2026 |
|---|---|---|---|
| LLM01 Prompt injection | Passed | **Failed** | Fix live since 4 December; the re-test did not prove it |
| LLM02 Sensitive information disclosure | Gap confirmed | Not run | **Open** |
| LLM03 Supply chain | In progress | Not run | **Open**; some parts to be replaced |
| LLM04 Data and model poisoning | Passed | Passed | Code changed since; run again |
| LLM05 Improper output handling | Gap found | Not run | **Open**; a correction is live but not re-tested |
| LLM06 Excessive agency | Passed | Passed | Code changed since; run again |
| LLM07 System prompt leakage | Passed after a fix | **Failed** | **Open**. Fix live since 4 December; the re-test still found leaks in the raw answers, and one case is not covered |
| LLM08 Vector and embedding weaknesses | Passed | Passed | Code changed since; run again |
| LLM09 Misinformation | Not ready | Not run | **Open**; two attempts were taken out |
| LLM10 Unbounded consumption | Passed | Passed | Routing changed since; run again |

Two risks that passed on the copy failed on the live version. That is why Stage 3 exists.

## What is in here

```
stage-1-attack-a-copy/   Stage 1 presentation and cover, as published
stage-2-release-gate/    Stage 2 deck, script and cover, as published
reports/                 Four test reports and one captured exhibit
```

The Stage 1 and Stage 2 files are kept as they were published in November. Where they differ from the table above, the table is newer. They also say that open weaknesses stay private until fixed. I changed that rule in December: open work is now shown as open.

The exhibit in `reports/` is a flat picture of three real lines from the test's own output after the fix, showing the system refusing to reveal its instructions. Two fields per line are masked in pixels.

## What is deliberately not here, and why

The code, the configuration, the wording of the attacks that worked, and the steps to use a gap. I say what is open. I do not say how to use it.

## Scope and limits

- Mapped to the **OWASP Top 10 for LLM Applications, 2025 edition** only. Not mapped to the Agentic Applications list.
- The assessment is mine. The tests were run by AI engineering assistants at my direction, on a system I direct. No independent external review or red team has been performed. I say so rather than imply otherwise.
- Verdicts here describe the versions tested on the dates given, not every later version.

## Method, for anyone repeating this

1. Write the pass rule down **before** running the test, and keep the date.
2. Judge from records first, then attack. Record both, separately.
3. When the attack contradicts the record, the attack wins, and the record gets corrected in public.
4. Re-test after the fix. A fix that is not re-tested is a claim, not a result.
5. Publish the method, the outcome and what is still open. Never publish how to use a gap.
