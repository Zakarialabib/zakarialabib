# Public project growth plan

Goal: make the Laravel/PHP work easy to find and verify for hiring teams. Rust
crates are a secondary, honest signal of range and growth. No paid promotion, no
fake stars, no claims without evidence.

## 1. GitHub surface (do first)

- **Pinned repos, in order:** `myStockMaster`, `Laravel-Ecommerce`, `smeMaster`,
  `tv-rs`, `cctv-rs`, `mediamaster-rs`, then `masterBuilder`,
  `local-agentic-proxy`, `local-rag-proxy`. Profile README leads with Laravel/PHP;
  the last three are the newer desktop/agent projects.
- **README structure for every flagship:** one-line promise, screenshot/GIF,
  60-second install, problem → design → evidence → API, license, contribution,
  link back to the profile and the other projects.
- **Descriptions and topics:** already aligned via `gh api` on 2026-12-14 for
  `myStockMaster`, `Laravel-Ecommerce`, `smeMaster`, `tv-rs`, `cctv-rs`,
  `mediamaster-rs`. `laravel-wms` and `rustools-mcp` are archived, so they cannot
  be edited — leave them as history.
- **New public repos:** `masterBuilder` (public, Apache-2.0, default branch `dev`)
  and `local-agentic-proxy` / `local-rag-proxy` (default branch `main`). They are
  local/early-stage, not production services; label them that way in pins/READMEs.
- **Releases:** tag a stable release with notes and a demo image; hiring teams
  read releases before code.
- **Discussions/issues:** answer every issue with a deterministic reproduction;
  convert good answers into docs.

## 2. Community channels (one post per week, not crossposted verbatim)

| Channel | Angle | Proof to include | CTA |
| :--- | :--- | :--- | :--- |
| `r/laravel` | "How I built an inventory/ERP for SMEs from a family business pain" | 444 stars, 169 forks, feature list, screenshot | Repo link + "what would you improve?" |
| Laracasts forum | "Multi-warehouse stock in Livewire: the domain model I landed on" | Code excerpt from `app/Models`, `app/Actions` | Discuss modelling, not self-promo |
| DEV.to / Hashnode | "TALL Stack in production: 5 years, 3 open-source apps" | Links to three Laravel repos, measured stats | Link to profile |
| LinkedIn | Short post: "From inventory pain to 444 stars" with one screenshot | Star/fork numbers, what it solved | Profile link |
| Show HN | Only for the strongest, demo-backed release | Live demo URL, architecture diagram | Repo link |
| Laravel Discord / local meetups | Answer questions; link only when directly relevant | Working example | Repo link |

Rule: write the article first, then drop the repo link at the end. Drive traffic
with the problem story, not with "please star".

## 3. Packagist packages (one per month)

Extract reusable pieces from `myStockMaster` rather than writing new demo code.
Candidate areas seen in the repo tree: `app/Actions`, `app/Helpers`, `app/Rules`,
`app/Scopes`, `app/Services`, `app/Support`, `app/Traits`, `app/Exports`,
`app/Imports`.

| Candidate package | Value | Effort |
| :--- | :--- | :--- |
| `stock-movement` | Multi-warehouse stock ledger with deterministic adjustments | M |
| `livewire-query-table` | Reusable TALL filter/sort/paginate table | M |
| `audit-trail` | Append-only actor/action/entity log | S |
| `import-export-pipeline` | Reusable typed import/export steps | M |

Checklist per package: MIT license, `composer.json` with Laravel auto-discovery,
PHPUnit tests, README with install + example, GitHub releases, then submit to
Packagist. Each package links back to `myStockMaster` and the profile.

## 4. Measurement

- GitHub Insights → traffic (views/clones) and referral sources per repo.
- Stars/forks/issues closed per month; Packagist installs per package.
- Application conversations: record which repo/article a recruiter actually read.
- No number is claimed here that was not read from `gh` or crates.io on 2026-12-14.
