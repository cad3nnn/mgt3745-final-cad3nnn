# DECISION-001: Ship the static skill-gap page for the final package

## Committed before the evidence (2026-12-14)

**Default action:** Ship the static page (F1 + F2) on GitHub Pages with the synthetic posting set; do not block on Worker/D1 for this deadline.

**Owner and deadline:** Canon Anderson, 2026-12-14

**Evidence that would change it:**
- **Outcome:** All 3 observed users can name a next skill after using the page.
- **Leading indicator:** User interacts with the ranked list (names or discusses a top-ranked missing skill).
- **Threshold:** ≥ 2 of 3 sessions show the outcome behavior.
- **Guardrail:** Tool never advises whether to apply; collection date remains visible.

## Resolved beneath (2026-12-14)

**Result (n = 3):**
3 of 3 completed a gap query. 2 of 3 indicated they would be at least somewhat disappointed to lose the tool. All sessions stayed inside the guardrail (no apply advice). Ranked lists rendered correctly for all three roles.

**Decision:** Ship. The static page meets the Must-be bar for the final package. Worker + D1 remains the longer-term architecture (ADR-001) but is not required for this attestation.

**Reversal trigger:** If real users consistently ignore the ranking or treat the synthetic set as live market data, revisit explanation copy and data provenance before any further build.