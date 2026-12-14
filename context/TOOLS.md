```markdown
# TOOLS.md

| Tool | Purpose | Ring | Checked on | Limit or price | Exit |
|---|---|---|---|---|---|
| GitHub Pages | Host static skill-gap page | Adopt | 2026-12-14 | Free for public repos | Move files to any static host |
| Cloudflare Workers | Intended API runtime (not required for current demo) | Adopt | 2026-11-12 | Free 100k req/day | Rewrite Worker / use other host |
| Cloudflare D1 | Intended postings DB (not required for current demo) | Adopt | 2026-11-12 | Free tier row limits | `wrangler d1 export` |
| wrangler | Deploy/manage Workers & D1 | Trial → pinned | 2026-11-12 | Free with account | Pin version (done in package.json) |
| Node.js test runner | Evals | Adopt | 2026-12-14 | Built-in | None |
| Grok (xAI) | Drafting audit and process docs | Trial | 2026-12-14 | Usage-based | Human rewrite; DDRs |
| bolt.new | Builder (not used in final demo) | Hold | 2026-11-12 | Free + paid | Do not ship raw output |