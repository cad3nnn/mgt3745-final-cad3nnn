# Skill Gap for a Target Role

**One sentence:** A student targeting a tech role enters the skills they already have and sees the skills missing from a fixed set of postings for that role, ranked by how often they appear.

**Deployed:** https://cad3nnn.github.io/mgt3745-final-cad3nnn/
**Status:** Working static build of F1 + F2 (skill gap + ranking) with synthetic postings. No Worker/D1 required for the live demo; architecture still records the intended stack.
**Hours spent:** ~12 (final package window)

## See It Work

Open the deployed URL, enter skills (one per line or comma-separated), choose a role, and click **Show my gap**.

Screenshots of three real-user sessions are in [docs/img/](docs/img/).

## Who It Is For

A student deciding what to learn next for a target tech role. Job postings list different tools every cycle; the student cannot tell which skill is worth the next semester. Alternatives (scrolling LinkedIn, asking friends, guessing) do not show a ranked gap against a concrete role.

## Run It

# Static page (what is deployed)
# Visit: https://cad3nnn.github.io/mgt3745-final-cad3nnn/

npm install
npm test               # code evals in evals/The Record

## The Record

| Artifact | Link |
| --- | --- |
| Problem and success measures | context/PROJECT.md|
| Users and jobs | context/USERS.md |
| Features (EARS rows) | context/FEATURES.md |
| Architecture and ADRs | context/ARCHITECTURE.md, docs/ADR-001.md |
| Evals, RAT, Stakes, production verdict | context/EVALS.md|
| Delegation log | docs/DDR-LOG.md |
| Decision memo | docs/DECISION-001.md |
| Real-user feedback | docs/FEEDBACK.md |
| Scaffold audits | docs/AUDIT.md |
| Deployment notes | docs/DEPLOY.md |
| Self-review with Homogenization Check | docs/SELF-REVIEW.md |
| Sourcing Audit 1 | docs/SOURCING-AUDIT.md |

## AI Use

Grok (xAI) assisted with the Sourcing Audit, ADR-001 draft, the static skill-gap page, and several process documents (PROJECT, USERS, FEATURES, README, DECISION, SELF-REVIEW, AUDIT). All content was reviewed and edited by Canon Anderson. Detailed records are in docs/DDR-LOG.md.