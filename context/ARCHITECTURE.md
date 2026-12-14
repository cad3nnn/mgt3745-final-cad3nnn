# ARCHITECTURE.md

```mermaid
flowchart LR
  Browser --> Pages[GitHub Pages: index.html]
  Pages --> Data[Embedded synthetic posting set]
Deployed path (final package): Static page on GitHub Pages. Skills stay in the browser for one request. No student data is stored. No model call. No secrets. Intended longer-term path (ADR-001): Browser → Worker → D1 for postings; still no student skill storage.Decisions
ADR-001: Build on Workers + D1 + static; final demo ships static for speed and real-user access. See docs/ADR-001.md.
Trust Boundary
Crosses nothing outside the page in the deployed demo: skills are entered, compared to the embedded set, and discarded.
Never: student accounts, apply advice, live employer data, API keys in the browser.