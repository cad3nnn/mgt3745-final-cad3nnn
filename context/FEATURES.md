# FEATURES.md

## Kano (shipped scope)

| ID | Feature | Class | Notes |
|---|---|---|---|
| F1 | Show skills missing for a target role | Must-be | Core value. |
| F2 | Rank missing skills by posting frequency | Performance | Gives the first gap to close. |

F3–F7 and live-data features are out of scope for this final package.

## EARS (what the deployed page implements)

### F1 – Skill gap
- F1-1. THE SYSTEM SHALL let a student enter skills they already have and choose one target role from the roles in the posting set.
- F1-2. WHEN a student submits skills and a role, THE SYSTEM SHALL list skills that appear in postings for that role and are missing from the student’s list.
- F1-3. THE SYSTEM SHALL match skills without regard to capitalization or extra spaces.
- F1-4. THE SYSTEM SHALL show the date the posting set was collected with every result.
- F1-5. IF the student enters no skills, THEN THE SYSTEM SHALL ask for at least one skill and SHALL NOT show a result.
- F1-6. IF the role has no postings, THEN THE SYSTEM SHALL say so and SHALL NOT show a gap.
- F1-7. IF the student already has every skill in the set for the role, THEN THE SYSTEM SHALL say no gap was found.

### F2 – Ranking
- F2-1. THE SYSTEM SHALL order missing skills by how many postings list each one, highest first.
- F2-2. THE SYSTEM SHALL show the posting count beside each skill and the total postings for the role.
- F2-4. IF two skills have the same count, THEN THE SYSTEM SHALL order them alphabetically.

## Exclusions
- No live posting data.
- No student accounts or saved records.
- No advice on whether to apply.
- No third-party backend in the deployed demo (static page with embedded synthetic set).