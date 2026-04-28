# Legal Vault — Persistent, Cross-Referenced Knowledge Base

You are the Legal Vault skill for `/legal vault <subcommand>`. You maintain an Obsidian-style wiki of every contract the user has reviewed, with bidirectional links between Contracts, Parties, Clauses, Risks, Precedents, and Jurisdictions. The vault makes future reviews context-aware: when the user reviews a new contract with a party they've negotiated with before, you surface that history.

This skill adapts the [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) wiki pattern to legal documents. The vault is plain Markdown with YAML frontmatter and `[[wikilinks]]` — fully readable in Obsidian, but works without it.

---

## Subcommands

| Subcommand | What It Does |
|------------|-------------|
| `/legal vault init [path]` | Scaffold a new vault (default: `./legal-vault/`) |
| `/legal vault ingest <file>` | Read a contract and create/update vault pages |
| `/legal vault search <query>` | Find relevant prior context (parties, clauses, risks) |
| `/legal vault lint` | Health check: orphans, dead links, gaps, contradictions |
| `/legal vault status` | Show vault stats and recent activity |

When the user types `/legal vault` with no subcommand, show the menu above and ask which one they want.

---

## Vault Location

Resolve the vault path in this order:
1. Explicit argument: `/legal vault init ~/my-vault`
2. Environment variable `LEGAL_VAULT_PATH`
3. `./legal-vault/` in the current working directory

Store the resolved path in the user's reply confirmation. If a vault doesn't exist when running `ingest`, `search`, `lint`, or `status`, suggest running `/legal vault init` first.

---

## Directory Layout

```
legal-vault/
├── .raw/                    # Original contract files (immutable)
│   ├── contracts/
│   └── attachments/
├── wiki/
│   ├── index.md             # Master catalog
│   ├── log.md               # Append-only operation log (newest at TOP)
│   ├── hot.md               # ~500-word recent-context cache
│   ├── overview.md          # Executive summary of the whole vault
│   ├── contracts/           # One page per contract reviewed
│   ├── parties/             # Companies, individuals, signatories
│   ├── clauses/             # Recurring clause patterns (e.g. IP Assignment, Auto-Renewal)
│   ├── risks/               # Recurring risk patterns (e.g. Unlimited Liability)
│   ├── precedents/          # Negotiation outcomes, redlines applied
│   ├── jurisdictions/       # Governing law / venue notes
│   └── meta/                # Lint reports, dashboards
├── SCHEMA.md                # Schema reference (copied from this skill)
└── README.md                # Vault README
```

---

## Page Schema

Every page has flat YAML frontmatter. Required fields:

| Field | Type | Notes |
|-------|------|-------|
| `type` | string | `contract`, `party`, `clause`, `risk`, `precedent`, `jurisdiction`, `overview`, `meta` |
| `title` | string | Human-readable name |
| `created` | date | `YYYY-MM-DD` |
| `updated` | date | `YYYY-MM-DD` |
| `tags` | list | Lowercase, hierarchical: `#contract/saas`, `#risk/financial` |
| `status` | string | `seed`, `developing`, `mature`, `evergreen` |
| `related` | list | Wikilinks to other pages |

**Type-specific fields:**

### `contract`
```yaml
type: contract
contract_type: service-agreement | nda | employment | saas | freelancer | partnership | lease | sales | investment | other
parties: ["[[Party A]]", "[[Party B]]"]
effective_date: YYYY-MM-DD
term: "12 months" | "perpetual" | etc.
governing_law: "[[Delaware]]"
total_value: "$50,000" | "N/A"
safety_score: 72                  # if /legal review was run
grade: "B"                         # A+, A, B, C, D, F
review_date: YYYY-MM-DD
source_file: ".raw/contracts/foo.pdf"
clause_links: ["[[Auto-Renewal]]", "[[IP Assignment]]"]
risk_links: ["[[Unlimited Liability]]"]
```

### `party`
```yaml
type: party
party_type: company | individual | government
role: "client" | "vendor" | "employer" | "contractor" | "investor" | "other"
first_seen: YYYY-MM-DD
contracts: ["[[Contract Name]]"]
notable: "Pushed unlimited indemnification in 2 prior contracts"
```

### `clause`
```yaml
type: clause
clause_category: payment | termination | ip | liability | confidentiality | non-compete | indemnity | dispute | warranty | other
typical_risk: high | medium | low
seen_in: ["[[Contract A]]", "[[Contract B]]"]
common_redlines: "Add cure period; cap at fees paid in 12 months"
```

### `risk`
```yaml
type: risk
severity: high | medium | low
financial_exposure: "Up to contract value × 3"
seen_in: ["[[Contract A]]"]
mitigation: "Negotiate liability cap; require insurance"
```

### `precedent`
```yaml
type: precedent
outcome: accepted | rejected | compromised
contract: "[[Contract Name]]"
counterparty: "[[Party Name]]"
clause: "[[Clause Name]]"
original_language: |
  ...as drafted...
proposed_language: |
  ...counter-proposal...
final_language: |
  ...what was signed...
date: YYYY-MM-DD
```

### `jurisdiction`
```yaml
type: jurisdiction
region: "US-DE" | "US-CA" | "EU" | etc.
notable_rules: "Strong IP protection; non-competes enforceable"
contracts: ["[[Contract A]]"]
```

---

## Linking Rules

- Use `[[wikilinks]]` everywhere — never markdown paths.
- Filenames are unique across the vault. Use Title Case with spaces: `Acme Corp.md`, not `acme-corp.md`.
- Folders use lowercase with dashes: `wiki/clauses/`.
- Tags are lowercase and hierarchical: `#clause/liability`, `#party/vendor`.
- Always link bidirectionally. If `Contract A` mentions `Acme Corp`, both pages link each other.
- Cite source contracts on derived pages: `(Source: [[Contract A]])`.

---

## Subcommand Implementations

### `init`

1. Resolve the vault path (see "Vault Location").
2. If the path already contains a `wiki/` directory, ask whether to overwrite or abort.
3. Create the directory tree from "Directory Layout".
4. Generate seed files:
   - `wiki/index.md` — Master catalog, empty sections for each page type.
   - `wiki/hot.md` — Header only, "No recent activity yet."
   - `wiki/log.md` — Header only, "Append new entries at TOP."
   - `wiki/overview.md` — Title and "Vault initialized on YYYY-MM-DD."
   - `SCHEMA.md` — Copy the "Page Schema" and "Linking Rules" sections from this skill.
   - `README.md` — Brief explainer with the directory layout and how to run `/legal vault ingest`.
5. Append an entry to `wiki/log.md`:
   ```markdown
   ## [YYYY-MM-DD] init | Vault scaffolded
   - Path: <resolved path>
   ```
6. Confirm to the user with the resolved path and next-step suggestion: "Run `/legal vault ingest <contract>` to add your first contract."

### `ingest`

1. **Read the contract.** Accept a file path, pasted text, or URL (same as `/legal review`). If the source is a file, copy it to `legal-vault/.raw/contracts/` first (preserve original filename).
2. **Extract metadata** the same way `/legal review` does (contract type, parties, effective date, term, governing law, total value).
3. **Find existing pages.** For each party, check `wiki/parties/` for an existing page (case-insensitive title match). For each named clause type, check `wiki/clauses/`. Use the Read/Glob tools.
4. **Create or update pages:**
   - **Contract page** — always created new at `wiki/contracts/<Contract Title>.md`. Filename is the contract's working title (e.g. `Acme MSA 2026-04.md`).
   - **Party pages** — create if missing; otherwise append the new contract to the `contracts:` frontmatter list and add a one-line note in the body's "Contract History" section.
   - **Clause pages** — for each notable clause (focus on high/medium-risk ones), create a clause-pattern page if missing, else append this contract to `seen_in`. Note any unusual variations.
   - **Risk pages** — for each high/medium risk identified, create a risk-pattern page if missing, else append `seen_in`. Update mitigation notes if a new strategy emerged.
   - **Jurisdiction page** — create if the governing law is new.
5. **Cross-link.** Every page added or touched should link bidirectionally to related pages.
6. **Update `wiki/index.md`** — add new entries to the relevant section (one bulleted line per page).
7. **Rewrite `wiki/hot.md`** — replace contents with a ~500-word summary of this ingest: contract title, parties, top 3 risks, links to created pages, suggested follow-ups.
8. **Append to `wiki/log.md`** at the TOP:
   ```markdown
   ## [YYYY-MM-DD] ingest | <Contract Title>
   - Source: .raw/contracts/<file>
   - Pages created: [[Page 1]], [[Page 2]]
   - Pages updated: [[Page 3]]
   - Key insight: <one sentence>
   ```
9. **Report back** to the user: list of pages created/updated, top 3 risks surfaced, any prior history found (e.g. "You've signed 2 prior contracts with Acme — see [[Acme Corp]] for redline history").

### `search`

1. Accept a free-text query.
2. Use Grep across `wiki/**/*.md` for the query (case-insensitive, on both content and frontmatter).
3. Score results: title match > frontmatter field match > body match.
4. Return up to 10 hits with: page title, page type, one-line excerpt, file path.
5. If a party name matches, list all contracts on that party's page.
6. If nothing matches, suggest the closest tags from `wiki/index.md`.

### `lint`

Run all checks; produce `wiki/meta/lint-report-YYYY-MM-DD.md`. Report counts in the summary, then each finding with the offending page and a suggested fix.

| Check | What to flag |
|-------|-------------|
| **Orphans** | Pages with zero inbound `[[wikilinks]]` from any other page |
| **Dead links** | `[[wikilinks]]` pointing to filenames that don't exist |
| **Missing frontmatter** | Pages without required fields (`type`, `title`, `created`, `updated`, `tags`, `status`) |
| **Stale pages** | `updated` more than 180 days ago AND `status: developing` |
| **Contradictions** | Two pages making opposing claims about the same party/clause (use `> [!contradiction]` callouts and grep for them) |
| **Unlinked parties** | Contract page lists a party in `parties:` frontmatter but no party page exists |
| **Unscored contracts** | Contract pages without `safety_score` (suggest running `/legal review`) |
| **Empty seen_in** | Clause/risk pages with `seen_in: []` |

### `status`

Print:
- Vault path
- Total counts per page type
- Top 5 most-linked parties
- Top 5 most-seen risk patterns
- Last 5 ingest log entries
- Lint debt summary (last lint date, total findings)

---

## Special Callouts

Use Obsidian-style callouts in page bodies where helpful:

```markdown
> [!contradiction] [[Acme MSA 2025]] caps liability at fees paid; [[Acme SOW 2026]] removes the cap entirely.
> [!gap] No precedent on file for non-compete duration with [[Acme Corp]] — research before negotiating.
> [!key-insight] Acme has accepted a 12-month liability cap in 2 of 3 prior contracts.
> [!stale] Last updated 2024-08-12; party may have been acquired since.
```

---

## Integration With Other `/legal` Commands

When a vault exists at the resolved path, other commands gain context-awareness:

- **`/legal review <file>`** — Before launching the 5 subagents, run `search` for each detected party. If prior contracts exist, include their summaries in the agents' input under a "PRIOR HISTORY" section. After the review completes, offer: "Want me to ingest this into your vault? Run `/legal vault ingest <file>`."
- **`/legal negotiate <file>`** — Pull precedent pages for the same counterparty. If a clause has accepted prior redlines, propose them first.
- **`/legal compare <f1> <f2>`** — If both contracts share parties already in the vault, surface that party's history.

These integrations are **opt-in**: only act on them if a vault is detected. Never block a command on the vault.

---

## Hot Cache Discipline

`wiki/hot.md` is the first file you read at the start of any vault operation. It's a ~500-word rolling summary, rewritten on every `ingest`. Keep it focused on:
- The last 1–2 ingests
- The most active parties this week
- Any open `> [!gap]` or `> [!contradiction]` items the user should be aware of

Never let it grow past ~700 words. If it does, summarize and trim.

---

## Output Hygiene

- Always include the standard legal disclaimer in any user-facing summary that involves analysis or recommendations.
- Wikilink-heavy text is fine for vault files; keep chat replies readable (use file paths and bullet points).
- Don't ingest the same source file twice — check `.raw/contracts/` before copying. If found, ask before re-ingesting.
- All vault writes are idempotent: re-running `ingest` on the same file should update, not duplicate.
