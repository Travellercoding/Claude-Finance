# Claude Finance — Skills

Agent Skills for financial-services workflows, downloaded from Anthropic's
[Agents for financial services](https://www.anthropic.com/news/finance-agents)
announcement. Source: [anthropics/financial-services](https://github.com/anthropics/financial-services)
(see `SOURCE_COMMIT` for the exact commit).

The source repo bundles the same skills twice — once standalone by domain
(`vertical-plugins/`) and once duplicated into each self-contained agent
(`agent-plugins/`). This repo keeps only the deduplicated, canonical copies,
organized by domain/partner:

```
skills/
  wealth-management/    client-report, client-review, financial-plan,
                        investment-proposal, portfolio-rebalance, tax-loss-harvesting
  private-equity/       ai-readiness, dd-checklist, dd-meeting-prep, deal-screening,
                        deal-sourcing, ic-memo, portfolio-monitoring, returns-analysis,
                        unit-economics, value-creation-plan
  equity-research/      catalyst-calendar, earnings-analysis, earnings-preview,
                        idea-generation, initiating-coverage, model-update,
                        morning-note, sector-overview, thesis-tracker
  financial-analysis/   3-statement-model, audit-xls, clean-data-xls,
                        competitive-analysis, comps-analysis, dcf-model, deck-refresh,
                        ib-check-deck, lbo-model, ppt-template-creator, pptx-author,
                        skill-creator, xlsx-author
  fund-admin/           accrual-schedule, break-trace, gl-recon, nav-tieout,
                        roll-forward, variance-commentary
  investment-banking/   buyer-list, cim-builder, datapack-builder, deal-tracker,
                        merger-model, pitch-deck, process-letter, strip-profile, teaser
  operations/           kyc-doc-parse, kyc-rules
  lseg/                 bond-futures-basis, bond-relative-value, equity-research,
                        fixed-income-portfolio, fx-carry-trade, macro-rates-monitor,
                        option-vol-analysis, swap-curve-strategy   (partner: LSEG)
  spglobal/             earnings-preview-beta, funding-digest, tear-sheet
                        (partner: S&P Global / Kensho)
```

66 skills total. Each skill folder contains a `SKILL.md` (with `name` and
`description` frontmatter Claude uses to decide when to trigger it) plus any
supporting scripts, references, or templates it needs.

## What each skill does

### wealth-management
- **client-report** — Generate professional client-facing performance reports with portfolio returns, allocation breakdowns, and market commentary.
- **client-review** — Prepare for client review meetings with portfolio performance summary, allocation analysis, talking points, and action items.
- **financial-plan** — Build or update a comprehensive financial plan covering retirement projections, education funding, estate planning, and cash flow analysis.
- **investment-proposal** — Create professional investment proposals for prospective clients, covering approach, allocation, expected outcomes, and fees.
- **portfolio-rebalance** — Analyze portfolio allocation drift and generate rebalancing trade recommendations, considering tax and cost impact.
- **tax-loss-harvesting** — Identify tax-loss harvesting opportunities across taxable accounts and track wash-sale risk.

### private-equity
- **ai-readiness** — Scan the portfolio for the highest-leverage AI opportunities and rank where to deploy operating-partner time.
- **dd-checklist** — Generate and track due diligence checklists tailored to sector, deal type, and complexity.
- **dd-meeting-prep** — Prepare for due diligence meetings with targeted question lists for management, experts, and references.
- **deal-screening** — Screen inbound deal flow (CIMs, teasers, broker materials) against fund investment criteria.
- **deal-sourcing** — Discover target companies, check CRM for existing relationships, and draft founder outreach.
- **ic-memo** — Draft a structured investment committee memo synthesizing diligence findings and deal terms.
- **portfolio-monitoring** — Track portfolio company performance against plan and flag variances to budget.
- **returns-analysis** — Build IRR/MOIC sensitivity tables across entry multiple, leverage, exit multiple, and hold period.
- **unit-economics** — Analyze ARR cohorts, LTV/CAC, net retention, and margin waterfall for software/SaaS targets.
- **value-creation-plan** — Structure post-acquisition value creation plans with an EBITDA bridge and 100-day priorities.

### equity-research
- **catalyst-calendar** — Build and maintain a calendar of catalysts across a coverage universe.
- **earnings-analysis** — Create professional earnings update reports for companies already under coverage.
- **earnings-preview** — Build pre-earnings analysis with estimate models and scenario frameworks.
- **idea-generation** — Systematic stock screening and investment idea sourcing.
- **initiating-coverage** — Create institutional-quality initiation reports through a verified multi-task workflow.
- **model-update** — Update financial models with new quarterly data, guidance, or macro changes.
- **morning-note** — Draft concise morning meeting notes on overnight developments and trade ideas.
- **sector-overview** — Create industry/sector landscape reports covering dynamics, players, and themes.
- **thesis-tracker** — Maintain and update investment theses with key data points and milestones.

### financial-analysis
- **3-statement-model** — Complete and populate 3-statement financial model templates (IS, BS, CFS).
- **audit-xls** — Audit a spreadsheet for formula accuracy, errors, and common mistakes.
- **clean-data-xls** — Clean messy spreadsheet data — whitespace, casing, text-as-numbers, dates, duplicates.
- **competitive-analysis** — Framework for competitive landscape decks — positioning, deep-dives, synthesis.
- **comps-analysis** — Build institutional-grade comparable company analyses with valuation multiples and benchmarking.
- **dcf-model** — Build a DCF model for equity valuation from SEC filings and analyst reports.
- **deck-refresh** — Update a presentation with new numbers — quarterly refreshes, comp rolls, rebased data.
- **ib-check-deck** — Quality-check a pitch deck for number consistency and data-narrative alignment.
- **lbo-model** — Complete LBO model templates for private equity transactions and deal materials.
- **ppt-template-creator** — Create reusable PPT-template skills from a user-provided PowerPoint template.
- **pptx-author** — Produce a `.pptx` file on disk headlessly, without driving a live PowerPoint app.
- **skill-creator** — Guide for creating or updating Claude skills.
- **xlsx-author** — Produce a `.xlsx` file on disk headlessly, without driving a live Excel app.

### fund-admin
- **accrual-schedule** — Build the period-end accrual schedule with cited support and draft JEs.
- **break-trace** — Root-cause a reconciliation break back to its originating entry.
- **gl-recon** — Reconcile general ledger to subledger, surface breaks, and classify them.
- **nav-tieout** — Tie an LP statement to the fund's NAV pack before LP statement release.
- **roll-forward** — Build a roll-forward schedule for a balance-sheet account, each component tied to support.
- **variance-commentary** — Write flux commentary for P&L/balance-sheet lines over threshold, driver explained.

### investment-banking
- **buyer-list** — Build and organize a universe of potential acquirers for sell-side M&A.
- **cim-builder** — Structure and draft a Confidential Information Memorandum for sell-side M&A.
- **datapack-builder** — Build financial services data packs from CIMs, filings, web search, or MCP sources.
- **deal-tracker** — Track multiple live deals with milestones, deadlines, and status updates.
- **merger-model** — Build accretion/dilution analysis, pro forma EPS impact, and synergy sensitivities.
- **pitch-deck** — Populate investment banking pitch deck templates with source data.
- **process-letter** — Draft process letters and bid instructions for sell-side M&A.
- **strip-profile** — Create investment banking strip profiles (company profiles) for pitch books.
- **teaser** — Draft anonymous one-page company teasers for sell-side M&A.

### operations
- **kyc-doc-parse** — Parse an onboarding packet into structured KYC fields (identity, ownership, source of funds).
- **kyc-rules** — Apply the firm's KYC/AML rules grid to a parsed onboarding record and assign a risk rating.

### lseg (partner: LSEG)
- **bond-futures-basis** — Analyze bond futures basis, cheapest-to-deliver, and implied repo rate.
- **bond-relative-value** — Bond relative value via pricing, curve context, spreads, and scenario stress testing.
- **equity-research** — Equity research snapshots combining consensus estimates, fundamentals, and prices.
- **fixed-income-portfolio** — Review fixed income portfolios with pricing, cashflows, and scenario analysis.
- **fx-carry-trade** — Evaluate FX carry trades using spot, forwards, rate differentials, and vol.
- **macro-rates-monitor** — Build macro/rates dashboards with indicators, yield curves, and swap spreads.
- **option-vol-analysis** — Analyze option volatility — vol surface, Greeks, implied vs realized.
- **swap-curve-strategy** — Analyze the swap curve with government/inflation overlays for curve trades.

### spglobal (partner: S&P Global / Kensho)
- **earnings-preview-beta** — Generate a concise earnings preview using transcripts, competitor landscape, and valuation.
- **funding-digest** — Generate a one-page PowerPoint slide summarizing recent funding-round activity.
- **tear-sheet** — Generate company tear sheets using S&P Capital IQ data via the Kensho MCP server.

## License

Apache License 2.0 (see `LICENSE`). See `NOTICE` for per-partner attribution
(LSEG, S&P Global/Kensho) and the important-info disclaimer from the source
repository: nothing here constitutes investment, legal, tax, or accounting
advice.

## MCP Connectors

`.mcp.json` in the repo root wires up 12 financial-data MCP servers that the
skills can call for real-time data — Daloopa, Morningstar, S&P Global (Kensho),
FactSet, Moody's, MT Newswires, Aiera, LSEG, PitchBook, Chronograph, Egnyte,
and Box.

Every one of these requires a paid subscription or OAuth-issued API key from
the provider. Claude Code will attempt to connect each on session start:
- If you have credentials, the provider's OAuth flow (or a token in the
  server's headers) will authorize the connection and its tools appear in the
  session.
- If you don't, the connection fails silently and the other servers keep
  working.

Also: the connections initialize when Claude Code loads the project — a
session already running when `.mcp.json` was added won't pick them up until
restart.

## Usage

Each `skills/<category>/<skill-name>/` directory is a self-contained
[Agent Skill](https://docs.claude.com/en/docs/build-with-claude/agent-skills).
`skills/` is the categorized, human-browsable copy documented above.

`.claude/skills/` holds the same 66 skills flattened one level (the layout
Claude Code actually scans for project-level skills — `.claude/skills/<name>/SKILL.md`).
Open this repo as a Claude Code project (or start a new session in it) and
they'll appear in the available-skills list automatically; a session already
running when these were added won't pick them up until it restarts.
