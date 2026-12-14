# PROJECT.md

## Problem

A student targeting a role in the tech industry reads postings that list tools and skills. The lists differ by company and change every hiring cycle. The student cannot tell which skill to learn next, so they guess, and a wrong guess costs a semester they cannot get back.

## Reframe

The original framing treated “getting a job offer” as the problem. The reframe puts the problem at the moment of choosing what to learn next. Solved now means a student can name their next skill, tie it to the role they are targeting, and say why that skill is worth closing first.

## Why it is wicked

There is no stopping rule: employers change the skills they ask for faster than any student can finish learning them. A choice of skills is good or bad, not true or false. The student is liable for the result.

## Success measures

| Type | Measure |
|---|---|
| Outcome | Student leaves a session able to name their next skill, the role it serves, and why. |
| Leading indicator | Student uses the ranked list (names a skill from the top of the gap) in a real session. |
| Guardrail | The tool never tells the student whether to apply; the decision stays with them. Collection date is visible so a frozen snapshot is not read as current. |

## Scope

- **In:** Enter current skills, pick a target role from a fixed set, see missing skills ranked by posting frequency.
- **Out:** Live job data, student accounts, applications, course enrollment, outreach tracking.

## Constraints

- Course stack and time: static page for the final demo; intended long-term stack remains Cloudflare Worker + D1.
- Data must be legal and available immediately → synthetic posting set collected 2026-10-20.