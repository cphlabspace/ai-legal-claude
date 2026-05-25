# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What This Is

**AI Legal Assistant** is a *Claude Code skills package*, not a runnable
application. It is a collection of Markdown prompt definitions (skills + agents)
plus one Python script for PDF generation. Users install it into their
`~/.claude/` directory via `install.sh`, then drive it from Claude Code with
`/legal <command>` slash commands.

There is **no build system, no test suite, no compiled artifacts, and no server**.
The "code" is overwhelmingly natural-language instructions in `.md` files that
Claude reads and executes at runtime. Editing this repo means editing prompts.

The product reviews contracts, scores risk, generates legal documents
(NDAs, ToS, privacy policies, agreements), checks compliance, and produces
client-ready PDF reports.

> **Disclaimer is load-bearing.** This tool explicitly does NOT provide legal
> advice. Every user-facing output must carry the legal disclaimer (see
> Conventions). Do not weaken, remove, or relocate it.

## Repository Layout

```
ai-legal-claude/
├── legal/
│   └── SKILL.md                    # Main orchestrator / command router for /legal
├── skills/                         # 13 sub-skills, one dir each, each holds a SKILL.md
│   ├── legal-review/SKILL.md       # Flagship: launches the 5 parallel agents
│   ├── legal-risks/                # Deep risk analysis
│   ├── legal-compare/              # Two-contract diff
│   ├── legal-plain/                # Legalese → plain English
│   ├── legal-negotiate/            # Counter-proposal generator
│   ├── legal-missing/              # Missing-protection finder
│   ├── legal-nda/                  # NDA generator
│   ├── legal-terms/                # Terms of service generator
│   ├── legal-privacy/              # Privacy policy generator
│   ├── legal-agreement/            # Business agreement generator
│   ├── legal-compliance/           # Compliance gap analysis
│   ├── legal-freelancer/           # Freelancer-perspective review
│   └── legal-report-pdf/           # PDF report generator (drives the Python script)
├── agents/                         # 5 subagent prompts consumed by legal-review
│   ├── legal-clauses.md            # Clause identification        (20% of score)
│   ├── legal-risks.md              # Risk scoring                 (25% of score)
│   ├── legal-compliance.md         # Regulatory flags             (20% of score)
│   ├── legal-terms.md              # Obligations & deadlines      (15% of score)
│   └── legal-recommendations.md    # Specific fixes               (20% of score)
├── scripts/
│   └── generate_legal_pdf.py       # ReportLab PDF generator (reads a JSON data file)
├── templates/
│   └── contract-review-template.md # Reference report structure
├── assets/banner.svg
├── generate_sample_contract.py     # Builds sample-contract.pdf for manual testing
├── sample-contract.pdf             # Sample input for trying /legal review
├── install.sh / uninstall.sh       # Copy files into / remove from ~/.claude
└── README.md
```

## Architecture & Runtime Flow

1. **Routing.** `legal/SKILL.md` is the orchestrator. It defines the `/legal`
   command menu and a routing table mapping each subcommand (e.g.
   `/legal review`) to a skill directory under `skills/`.
2. **Skills.** Each `skills/<name>/SKILL.md` is a self-contained prompt telling
   Claude how to perform one command. Most follow a **Phase 1 → Phase N**
   structure (ingest input → analyze → produce output → present to user).
3. **The flagship fan-out.** `/legal review` (`skills/legal-review/SKILL.md`) is
   the only command that uses subagents. It:
   - ingests + classifies the contract (Phase 1),
   - launches all **5 agents in `agents/` in parallel** via the Agent tool,
     each receiving the full contract text + type + metadata (Phase 2),
   - aggregates their outputs into a single **Contract Safety Score (0–100)**
     using the fixed weights above, and writes `CONTRACT-REVIEW-<name>-<date>.md` (Phase 3),
   - presents the score and top risks to the user (Phase 4).
4. **PDF generation.** `/legal report-pdf` finds the most recent review markdown,
   extracts its data, and renders a styled PDF via `scripts/generate_legal_pdf.py`.

Data flow for a full review:
`contract → legal/SKILL.md → legal-review → 5 agents → CONTRACT-REVIEW-*.md → legal-report-pdf → PDF`

## Working in This Repo

### Editing skills and agents
- Skills and agents are **prompts**. Treat changes the way you'd treat code:
  preserve the existing phase structure, table formats, and output schemas,
  because downstream steps parse them (e.g. `legal-report-pdf` greps the review
  markdown for "Contract Safety Score", risk tables, etc.).
- If you change the **output format** of `legal-review` or any agent, check that
  `skills/legal-report-pdf/SKILL.md` and `scripts/generate_legal_pdf.py` still
  agree with it.
- The 5 agent weights (20/25/20/15/20 = 100%) are referenced in `README.md`,
  `legal/SKILL.md`, and `skills/legal-review/SKILL.md`. Keep them in sync.
- When adding a new command, update **all** of: `legal/SKILL.md` (menu + routing
  table), `install.sh` (the `SKILLS=(...)` array), `uninstall.sh`, and `README.md`.

### The PDF script
- `scripts/generate_legal_pdf.py` is real Python. Its actual CLI is:
  ```bash
  python3 scripts/generate_legal_pdf.py <json_data_file> [output_path]
  ```
  It reads a **JSON** data file (keys like `missing_protections`, `next_steps`,
  score, grade, clauses, etc.) and writes a PDF (default
  `CONTRACT-REVIEW-REPORT.pdf`). It requires `reportlab`.
- **Known inconsistency:** `skills/legal-report-pdf/SKILL.md` describes the
  script as `generate_pdf_report.py` invoked with `--input/--output` flags. That
  file name and flag interface do **not** match the real script. If you touch the
  PDF path, reconcile the skill prompt with the actual script rather than trusting
  the prompt.

### Manual testing (there is no automated test suite)
- Regenerate the sample contract: `python3 generate_sample_contract.py`
  (writes `sample-contract.pdf`; requires `reportlab`).
- Exercise the PDF generator directly by handing it a JSON data file matching the
  keys the script reads, then open the resulting PDF.
- End-to-end skill behavior can only be verified inside Claude Code by running the
  `/legal` commands against a contract — there is no CLI harness for it.

### Install / uninstall
- `install.sh` copies `legal/SKILL.md`, the 13 `skills/*/SKILL.md`, the 5
  `agents/*.md`, `scripts/*.py`, and `templates/*.md` into `~/.claude/skills/`
  and `~/.claude/agents/`. It works from a local clone or via `curl | bash`
  (clones the GitHub repo to a temp dir).
- Editing files in this repo does **not** affect an installed copy until the
  user re-runs `install.sh`.

## Conventions

- **Legal disclaimer on every output.** Each user-facing deliverable starts with:
  ```
  ⚠️ LEGAL DISCLAIMER: This analysis is AI-generated and does not constitute legal advice.
  It is intended as a starting point for review. Always consult a licensed attorney before
  signing contracts or relying on generated legal documents.
  ```
- **Risk indicators:** 🔴 High Risk · 🟡 Medium Risk · 🟢 Low Risk, used consistently
  across skills, agents, and the PDF.
- **Risk scoring:** agents score clauses 1–10 with a documented composite formula
  (Severity 40% / Likelihood 25% / Financial 20% / Asymmetry 15%); the aggregate
  Contract Safety Score is 0–100 with letter grades (A+→F).
- **Output file naming** (saved to the user's working directory):
  `CONTRACT-REVIEW-<name>-<date>.md`, `NDA-<party>-<date>.md`,
  `TERMS-OF-SERVICE-<company>-<date>.md`, `PRIVACY-POLICY-<company>-<date>.md`,
  `CONTRACT-COMPARISON-<date>.md`.
- **Tone:** professional but plain-spoken. Always explain *why* something is risky
  and suggest specific replacement language, not just *that* it is risky.
- **SKILL.md frontmatter is inconsistent.** Some skills (e.g. `legal-nda`,
  `legal-risks`, `legal-compare`) begin with YAML frontmatter
  (`name` / `description` / `command`); others (e.g. `legal-review`,
  `legal-compliance`, and the orchestrator) start directly with an H1 heading.
  When adding a new skill, prefer including the YAML frontmatter for consistency
  with the documented Claude Code skill format.

## Git Workflow

- Active development branch for this work: **`claude/claude-md-docs-6cL0y`**.
  Develop here, commit with clear messages, and push with
  `git push -u origin claude/claude-md-docs-6cL0y`. Do not push to other
  branches without explicit permission, and do not open a PR unless asked.
- Remote: `origin` → `cphlabspace/ai-legal-claude`.

## Requirements

- **Claude Code** (the runtime that executes these skills/agents).
- **Python 3.8+** and **`reportlab`** (`pip3 install reportlab`) — only needed for
  PDF generation and for regenerating the sample contract.
