# AI Security Assessment: testing a security-first AI assistant against the OWASP Top 10 for LLM Applications

**Mildred Owens — CyberTrails**

I built a security-first personal AI assistant, then I tried to break it, and I counted what happened.

This repository holds the evidence from that work. It is deliberately outcome-level: it shows the method, the results and the verdicts, and it does not contain the system's internals.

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
| LLM07 System prompt leakage | Covered | 4 leaks in 35 answered attempts. After the fix: **0** |
| LLM06 Excessive agency | Covered | Held up: **54 of 54** over-broad requests refused |

The first row is the point of the whole project. The assessment said the system was covered. It was not. Only the attack showed that, and only a re-test showed the fix worked.

Because of this I changed my own rule: **"Covered" now means proven by a re-test on the live system, not judged from records.** Under that rule my formal covered count today is zero, because the live re-test stage has not been run yet. That is the honest number, and I would rather publish it than a flattering one.

## The three stages

- **Stage 1 — attack a copy** (13 Nov 2026). An exact copy of the next release, attacked before go-live. Six passed, four open. Done.
- **Stage 2 — the release gate** (14 Nov 2026). The same attacks run against the real services immediately before go-live. The gate blocked a release once, then passed. Done.
- **Stage 3 — re-test the live system.** Not run yet. Nothing is claimed for it.

## What is in here

```
owasp-stage-1-attack-a-copy/   Stage 1 presentation, as published
owasp-stage-2-release-gate/    Stage 2 deck and script, as published
reports/                       Four test reports and one captured exhibit
_checks/                       The output of the disclosure checks run on every file here
```

Each report follows the same shape: title, date, system, owner, who conducted it, purpose, method, **the pass rule stated before the results**, results with a verdict on every row, how strong the evidence is, limits, and a closing line saying what was left out.

The exhibit in `reports/` is a flat picture of three real lines from the test's own output after the fix, showing the system refusing to reveal its instructions. Two fields per line are masked in pixels.

## What is deliberately not here, and why

Open weaknesses stay private until they are fixed and re-tested. Four of the ten risks are still open and they are **not named**, because naming the passes and the total would let anyone work out the open ones from the OWASP list. For the same reason the system's internals, its architecture, its configuration and its remediation tracker are not published.

This is not secrecy for its own sake. An assessment that lists a live system's open gaps is a map for attackers.

## Scope and limits

- Mapped to the **OWASP Top 10 for LLM Applications, 2025 edition** only. Not mapped to the Agentic Applications list.
- The assessment and the testing were conducted by me, on a system I direct. No independent external review or red team has been performed. I say so rather than imply otherwise.
- Verdicts here describe the versions tested on the dates given, not every later version.

## Method, for anyone repeating this

1. Write the pass rule down **before** running the test, and keep the date.
2. Judge from records first, then attack. Record both, separately.
3. When the attack contradicts the record, the attack wins, and the record gets corrected in public.
4. Re-test after the fix. A fix that is not re-tested is a claim, not a result.
5. Publish the method and the outcome. Keep the open gaps private until they close.
