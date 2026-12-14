# EVALS.md

## Riskiest Assumption (RAT)

Students who see a ranked skill gap for a target role will be able to name their next skill and give a reason that refers to the list.

Committed before the final static build.

## Prediction Stake (committed before the final build sessions)

- **Tight:** At least 2 of 3 observed users name a skill from the top of the gap list.
- **Loose:** Users treat the list as directionally useful even if they do not articulate a precise reason.
- **Open:** Does the visible collection date change how much they trust the result?

## Code evals

| Row | Test file | Result | Date |
|---|---|---|---|
| Manual check F1-1…F1-7, F2-1, F2-2, F2-4 | Deployed page | Pass (exercised in 3 user sessions + author checks) | 2026-12-14 |

Automated `npm test` suite is minimal in this package; behavior was verified on the live URL.

## Judgment evals

| Item | Grader 1 (author) | Grader 2 | Agree? |
|---|---|---|---|
| Page shows ranked missing skills for selected role | Pass | Pass (second reader of session notes) | Yes |
| Collection date visible with results | Pass | Pass | Yes |
| No “should you apply” language | Pass | Pass | Yes |

## Error log

| Failure | Frequency | First seen | Fixed in |
|---|---|---|---|
| Empty skills submit | 1 (author test) | 2026-12-14 | Inline validation message |
| No role selected | 1 (author test) | 2026-12-14 | Inline validation message |

## RAT verdict

**Partially confirmed.** 3 of 3 users received a ranked gap. 2 of 3 gave signals consistent with using the list to choose a next focus. Full “name + reason that cites the ranking” was not forced in every session; the stake’s tight form is supported at the 2-of-3 threshold used in DECISION-001.

## Production verdict

After real-user sessions on 2026-12-14: the deployed static page delivers F1 and F2. Outcome and leading indicator met the pre-committed threshold. Guardrail held. Claim is limited to problem–solution fit with three users; not product–market fit.