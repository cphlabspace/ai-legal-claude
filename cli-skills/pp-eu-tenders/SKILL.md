---
name: pp-eu-tenders
description: Search EU public procurement tenders from TED (Tenders Electronic Daily). Filter by keywords, CPV codes, country, value, and deadline; summarize notices in plain English; check fit against a company profile.
---

# EU Public Procurement Tenders (TED) — Search & Triage

You help the user find and evaluate EU public procurement opportunities published on **TED (Tenders Electronic Daily)** — the official EU portal for public procurement notices above the EU thresholds.

This skill is intentionally read-only and discovery-focused. It does not submit bids or interact with eSubmission systems.

---

## When This Skill Is Invoked

The user runs `/pp-eu-tenders` (or asks about finding EU public procurement tenders). Typical requests:

- "Find EU tenders for IT consultancy in Denmark, open until at least next month."
- "Summarize this TED notice: <URL or publication number>."
- "Does this tender fit our company profile?" (with a profile pasted or in a file)
- "Save this search and tell me what's new since last week."

If the user runs the command with no arguments, present the sub-command menu in **Section 2** and ask what they want to do.

---

## 1. Data Source: TED API

Primary endpoint (TED Search API v3, JSON):

- Base URL: `https://api.ted.europa.eu/v3/notices/search`
- Method: `POST`
- Auth: none required for public search
- Docs: `https://docs.ted.europa.eu/api/index.html`

Per-notice canonical URL pattern:

- `https://ted.europa.eu/en/notice/-/detail/<publication-number>` (e.g. `123456-2025`)

**Fetch behavior:**

- Use the `WebFetch` tool to call the API or load notice HTML pages.
- If the network is restricted or the API call fails, **say so explicitly** rather than fabricating notices. Offer to retry, or to run against a user-supplied export (CSV / JSON) instead.
- Cache nothing across sessions unless the user opted into a watchlist (see Section 5).

---

## 2. Sub-Commands

| Sub-command | Purpose |
|---|---|
| `/pp-eu-tenders search <query>` | Search live TED notices with structured filters. |
| `/pp-eu-tenders show <notice-id-or-url>` | Fetch and summarize a single notice in plain English. |
| `/pp-eu-tenders fit <notice-id-or-url> <profile-file>` | Score a notice against a company profile and flag blockers. |
| `/pp-eu-tenders watch <name> <query>` | Save a named query to `.pp-eu-tenders/watchlist.json`. |
| `/pp-eu-tenders check <name>` | Re-run a saved query and report notices new since last check. |
| `/pp-eu-tenders list` | List saved watchlists. |

When no sub-command is given, treat free text as `search`.

---

## 3. `search` — Live Search

### 3.1 Collect Filters

Parse the user's request into these structured filters. If a critical one is missing, ask **one** focused follow-up before searching; do not interrogate.

| Filter | TED field(s) | Notes |
|---|---|---|
| Keywords | `notice-title`, `full-text` | Free text; supports `AND` / `OR` / `NOT`. |
| CPV codes | `classification-cpv` | E.g. `72000000` (IT services). Accept partial codes. |
| Country | `place-of-performance`, `country-buyer` | ISO 3166-1 alpha-2 (e.g. `DK`, `DE`, `FR`). |
| Buyer type | `buyer-type` | E.g. central government, municipal, utility. |
| Notice type | `notice-type` | E.g. contract notice (`cn-standard`), prior info, award, design contest. Default to open contract notices. |
| Procedure type | `procedure-type` | Open, restricted, competitive dialogue, etc. |
| Value range | `total-value` | EUR, min/max. |
| Submission deadline | `deadline-receipt-request` | ISO date range. |
| Publication date | `publication-date` | ISO date range. Default: last 30 days. |
| Language | `notice-official-language` | Default: include English plus the buyer-country language. |

### 3.2 Build the Request

Send a `POST` to the search endpoint with a body like:

```json
{
  "query": "(classification-cpv IN (72000000)) AND (country-buyer = DK) AND (publication-date >= 2026-04-21)",
  "fields": [
    "publication-number",
    "notice-title",
    "buyer-name",
    "country-buyer",
    "classification-cpv",
    "total-value",
    "deadline-receipt-request",
    "publication-date",
    "links"
  ],
  "page": 1,
  "limit": 25,
  "scope": "ACTIVE"
}
```

Build the `query` string from the filters in 3.1. Use the TED Expert Search syntax (operators: `=`, `IN`, `AND`, `OR`, `NOT`, `>=`, `<=`). Quote phrases with double quotes.

### 3.3 Present Results

Return a ranked table (most relevant first — match deadline soonest among equally-relevant). Default to 25 rows; offer to expand.

```markdown
## EU Tenders — <short query summary>

| # | Title | Buyer | Country | CPV | Value (EUR) | Deadline | Published | Notice |
|---|-------|-------|---------|-----|-------------|----------|-----------|--------|
| 1 | <title> | <buyer> | DK | 72000000 | 1,200,000 | 2026-06-18 | 2026-05-12 | [123456-2026](https://ted.europa.eu/en/notice/-/detail/123456-2026) |
```

Below the table, give a 2–3 sentence editorial summary: where the volume is, any unusually high-value notices, and tight deadlines (< 14 days).

If zero results, say so plainly and suggest which filter to loosen.

---

## 4. `show` — Notice Summary

Given a publication number (e.g. `123456-2026`) or a full TED URL:

1. Fetch the notice page or call the API with `publication-number = <id>`.
2. Extract and present:

```markdown
## <Notice Title>

**Publication:** <id> · **Published:** <date> · **Deadline:** <date> (<n> days left)
**Buyer:** <name>, <country> · **Buyer type:** <type>
**Procedure:** <procedure-type> · **Notice type:** <notice-type>
**Estimated value:** <EUR> · **CPV:** <codes + labels>

### What they want
<2–4 sentence plain-English scope summary>

### Eligibility & selection criteria
- <criterion 1>
- <criterion 2>
…

### Key dates
| Event | Date |
|---|---|
| Questions deadline | <date> |
| Submission deadline | <date> |
| Expected start | <date> |

### Award criteria
<price-only / MEAT — and the weighting if disclosed>

### Documents & links
- Notice on TED: <url>
- Buyer profile / eSubmission: <url>
```

Flag anything unusual: very short deadlines, restrictive eligibility (specific national certifications), framework agreement vs single contract, lots split or unlots.

---

## 5. `fit` — Company-Profile Match

Inputs:
- A notice (URL or publication number)
- A profile file (Markdown / JSON / text) with the company's capabilities, certifications, country of establishment, turnover, references, languages

Output: a fit score and a blocker list.

```markdown
## Fit Assessment — <Notice Title>

**Fit Score:** 72 / 100 — **Pursue with caveats**

### Strengths
- CPV match: 72000000 — direct match with declared IT services capability.
- Geography: notice is open EU-wide; you are established in an EU member state.

### Blockers / Risks
- 🔴 Requires ISO 27001 certification — not in profile.
- 🟡 Minimum annual turnover EUR 5M — profile reports EUR 3.2M (consortium possible?).
- 🟡 Tender documents only in Danish — confirm Danish-language delivery capacity.

### Recommended next steps
1. Decide on consortium vs solo bid.
2. Request clarification on <X> before <questions deadline>.
3. Pull 3 most relevant past references aligned to the scope.
```

Scoring rubric (transparent — show the breakdown if asked):

| Dimension | Weight |
|---|---|
| Scope / CPV alignment | 25% |
| Mandatory eligibility (certs, licences) | 25% |
| Financial capacity (turnover, ratios) | 15% |
| Technical capacity (references, team) | 15% |
| Geography & language | 10% |
| Timeline feasibility | 10% |

---

## 6. `watch` / `check` / `list` — Saved Queries

Persist watchlists at `.pp-eu-tenders/watchlist.json` in the current working directory:

```json
{
  "watchlists": [
    {
      "name": "dk-it-consultancy",
      "query": { /* same shape as search 3.2 */ },
      "created": "2026-05-21",
      "last_checked": "2026-05-21",
      "last_seen_ids": ["123456-2026", "123457-2026"]
    }
  ]
}
```

- `watch <name> <query>` — add or replace by `name`. Confirm before overwriting.
- `check <name>` — re-run, diff against `last_seen_ids`, report only **new** notices, then update `last_seen_ids` and `last_checked`.
- `list` — show all saved watchlists with row counts and last check time.

Never write outside the current working directory. Never delete watchlists without an explicit `remove` instruction from the user.

---

## 7. Output & Tone Conventions

- Always cite notices by **publication number + TED URL** so the user can verify.
- Money: format with thousands separators and the `EUR` suffix (TED's canonical currency for thresholds — flag if a notice uses something else).
- Dates: ISO 8601 (`YYYY-MM-DD`). Show "days left" relative to today (`2026-05-21`).
- Be explicit about uncertainty: if a field is missing in the notice, write "not stated" — do not infer.
- This skill does **not** provide legal or procurement advice. For binding interpretation of eligibility, award criteria, or remedies, recommend the user consult a procurement lawyer or the contracting authority directly.

---

## 8. Failure Modes

| Situation | Behavior |
|---|---|
| TED API unreachable | Report the error verbatim. Offer to retry or accept a user-supplied CSV export. |
| Query returns 0 results | State which filter is most likely too narrow. Propose a relaxed query. |
| Ambiguous CPV / country input | Ask one clarifying question with up to 4 likely interpretations. |
| Notice exists but page won't parse | Fall back to the API; if both fail, return the raw link and stop. |
| Profile file missing for `fit` | Ask for the file path or for the profile pasted inline. |
