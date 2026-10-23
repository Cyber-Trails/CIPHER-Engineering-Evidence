# Engineering practices I defined for CIPHER

[← Evidence portfolio home](README.md)

**Scope:** the working rules I set, as project owner, for how CIPHER is built, released and documented. The AI coding agents that implement CIPHER work under these rules; I wrote the rules and I enforce acceptance. This page does not claim that I implemented the tooling behind them.

**Period:** standing rules written between September and October 2026 and recorded with dates in private project instructions.

| Practice | The rule I set | Why | Evidence and boundary |
|---|---|---|---|
| Known-good baseline and rollback | Before any change, record the live version as known-good, so a rollback is one redeploy | Every change must be reversible | Applied on each deployment record; rollback scripting done by AI agents |
| Isolated build before live | Build the whole feature, show it running outside the live assistant with real screenshots, then deploy | Live use is not a test bench | Screenshot/recording requirement in every run report |
| Commit is not approval | A commit is a bookmark; only my live test is acceptance | Tests passing ≠ fit for use (see [CE-18](case-studies/CE-18-fabricated-dashboard.md)) | Status words are fixed: WIP, built (isolated), deployed pending Owner acceptance, Owner-accepted |
| Honest status vocabulary | Nothing is called "accepted" unless I said so; planned work is never described as done | Credibility of every claim | Applied across milestone records and these case studies |
| Least privilege and review gates | Stop for approval before anything that touches security controls, paid services, protected assets or publication | Human authority over consequential actions (see [CE-01](case-studies/CE-01-least-privilege.md)) | I approve or decline each held item |
| Outside-code review | Before adopting any outside package: name, licence, origin, maintenance status and security notes are reviewed first | Supply-chain and licence risk (see [CE-29](case-studies/CE-29-dependency-continuity.md)) | Review notes produced by AI agents; adoption decisions are mine |
| Research before design | Study how established tools solve a problem before designing CIPHER's own version | Avoid guess-and-retry loops | Each brief records what was learned |
| Two-strike rule | If an approach fails twice on the same goal, stop, re-check the requirement and change method | Prevents repeated trial-and-error | Applied to repairs and visual work |
| Secrets and backups stay local | Backups go to one ignored local folder; never committed or pushed; pushes need my explicit approval | Confidentiality of private data | Local secret scanning before pushes is run by AI agents |
| Clean public lineage | Public material is published from a clean history, with private history kept private | Protect personal data and IP in git history | History review performed by AI agents at my request |

## What this demonstrates

Release management, change control, acceptance testing, least-privilege thinking and supply-chain awareness as a **project owner and acceptance tester**. It does not demonstrate hands-on implementation of CI/CD pipelines or scanning tools.
