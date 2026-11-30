# Approved evidence assets

This folder holds evidence that has been deliberately selected, screened and approved for publication.

## What is here

**[OWASP security assessment](owasp-assessment/)** — my assessment and adversarial testing of CIPHER against the OWASP Top 10 for LLM Applications (2025 edition). Two of the three test stages are complete. Includes the Stage 1 and Stage 2 presentations as originally published, four test reports, and one captured exhibit from the test output.

The headline finding: testing overturned two verdicts I had reached from system records. System prompt leakage was judged covered; the attack found 4 leaks in 35 answered attempts, and 0 after the fix. Because of that I changed my own standard so that "covered" requires a re-test on the live system.

## Publication rules for this folder

Only deliberately selected, individually screened material is published here. No private logs, raw chats, credentials, file-system paths, names of third parties, or sensitive architecture. Open weaknesses stay private until they are fixed and re-tested, because an assessment that lists a live system's open gaps is a map for attackers. Do not imply an evidence asset exists when it has not been selected.

Every file here was checked before publication: all text extracted and searched for terms that must not appear, every embedded image pulled out and inspected, metadata reviewed, and nothing flattened into an image, so the text stays selectable, searchable and accessible.
