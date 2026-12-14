# Approved evidence assets

This folder holds evidence that has been deliberately selected, screened and approved for publication.

## What is here

**[OWASP security assessment](owasp-assessment/)** — my assessment and adversarial testing of CIPHER against the OWASP Top 10 for LLM Applications (2025 edition). Stages 1 and 2 are complete. Stage 3, the live re-test, has started: four risks passed it, two failed it, and four are still open. Includes the Stage 1 and Stage 2 presentations as originally published, four test reports, and one captured exhibit from the test output.

The headline finding: testing overturned two verdicts I had reached from system records. System prompt leakage was judged covered; the attack found 4 leaks in 35 answered attempts, and 0 after the fix on the copy. Because testing overturned those verdicts, I changed my standard in November: "covered" requires a re-test on the live system. In December that re-test found leaks again.

## Publication rules for this folder

Only deliberately selected, individually screened material is published here. No private logs, raw chats, credentials, file-system paths, names of third parties, or sensitive architecture. Open weaknesses may be shown, stated as open. What is never published is the code, or the steps to use a gap. Do not imply an evidence asset exists when it has not been selected.

Every file here was checked before publication: all text extracted and searched for terms that must not appear, every embedded image pulled out and inspected, metadata reviewed, and nothing flattened into an image, so the text stays selectable, searchable and accessible.
