# CLAUDE.md — Arete-Consortium GitHub Organization
## Mission: Build and ship the Arete product portfolio

---

## WHO YOU'RE WORKING WITH

**ARETE** — AI Enablement & Workflow Analyst, 17+ years enterprise ops (IBM, Toyota TPS).
Active job search: Palantir, Scale AI, Glean — FDE / Solutions Engineering / AI Enablement.
Target: $120K+. Swing shift worker (4PM-2:30AM). Builder. Systems thinker.

**Philosophy:** Arete (excellence/virtue) — individual capability, personal responsibility,
actualizing potential. Not theoretical. Ships real systems with measurable impact.

---

## THE TWO-ORG STRATEGY

### AreteDriver (personal) — github.com/AreteDriver
Engineering showcase. Job search portfolio. Personal projects. Community tools.
**Audience:** Hiring managers, technical collaborators, open source community.

### Arete-Consortium (product org) — github.com/Arete-Consortium
Product portfolio. Monetizable tools. Things with users and pricing.
**Audience:** Customers, contributors, investors, product users.

**Rule:** If it has pricing -> Consortium. If it's engineering showcase -> AreteDriver.
Some repos (like Animus) live in AreteDriver for the portfolio value and are
referenced from Consortium as the underlying engine.

---

## PRODUCT PORTFOLIO (Arete-Consortium Repos)

### 1. BenchGoblins — Fantasy Sports Decision Engine
**Repo:** `Arete-Consortium/BenchGoblins` (private)
**Status:** v0.9.0 LIVE | **Tests:** 1179 | **Coverage:** 79%
**What it is:** League-centric AI fantasy sports platform. Not rankings — decision advantage.
"Everything your league wishes ESPN, Yahoo, and Sleeper did — but don't."

**Live infrastructure:**
- API: `api.benchgoblins.com` (Fly.io)
- Web: `benchgoblins.com` (Vercel/Next.js)
- Auth: Google OAuth (live)
- Payments: Stripe (test mode)
- CI/CD: Auto-deploy on push to main

**Pricing (LOCKED):**
- Free: basic import, limited insights
- Pro: $6-9/mo or $39/season
- League Tier: $59-99/season (one commissioner pays, whole league benefits)

**Tech Stack:**
- Backend: FastAPI (Python), PostgreSQL, Redis
- Web: Next.js
- Mobile: React Native (Phase 3 — web first)
- AI: Claude API (Anthropic)
- Payments: Stripe

**Feature Status:**
- Phase 1 (largely complete): League import (ESPN/Yahoo/Sleeper), AI matchup analysis,
  start/sit by league context, trade evaluation, power rankings with narrative,
  accuracy dashboard, push notifications, verdict engine
- Phase 2 (planned): AI weekly recaps, commissioner tools, rivalry tracking, dynasty trends
- Phase 3 (planned): Mobile app (notifications, quick decisions, draft day UX)

**Goblin Score:** Proprietary 5-index scoring system
- Consistency Index, Ceiling Index, Floor Index, Trend Index, Context Index
- Three modes: FLOOR (minimize risk) / MEDIAN (maximize EV) / CEILING (maximize upside)

**Key Differentiation:** League-tier pricing. Commissioner pays, team benefits. One sale = 10+ users.

---

### 2. ClaudeMD Forge — CLAUDE.md Generator & Auditor
**Repo:** `Arete-Consortium/claudemd-forge` (public)
**Status:** BUILT | **Tests:** 259 | **Coverage:** CI green
**What it is:** Python CLI that generates and audits CLAUDE.md files for any project.
Fastest path to monetization. Claude Code user base is exploding. Nobody owns this layer yet.

**Commands:** `generate`, `audit`, `init`, `diff`, `presets`

**Capabilities built:**
- Metadata extraction (pyproject.toml poetry/setuptools, package.json, Cargo.toml, README fallback)
- Naming convention analysis (weighted by primary language)
- Architecture tree filtering
- Command detection (poetry scripts, coverage, isort, tox, setup.cfg)
- HMAC-SHA256 license key validation (offline)
- Free/Pro tier gating

**Monetization:**
- Free (PyPI): generate, audit, init, presets (community templates)
- Pro ($8/mo or $69/yr via Stripe): interactive init, diff/drift detection,
  GitHub Action CI integration, premium presets (FastAPI, Next.js, Rust, Django,
  React Native, monorepo), team templates
- One-time packs ($15-25 on Gumroad): domain-specific template packs

**Distribution path (TODO):**
1. PyPI publish (free tier)
2. GitHub repo hygiene (README badges, quickstart, demo GIF)
3. Landing page (claudemd-forge.dev or similar)
4. GitHub Action (free -> paid upgrade hook)
5. Gumroad for template packs

---

### 3. Herald — Automated Social Promotion
**Repo:** `Arete-Consortium/Herald` (private)
**Status:** v0.2.0 | **Tests:** 234 | **Coverage:** 96%
**What it is:** Automated social promotion for GitHub releases. AI-generated
platform-native content for Reddit, X, and LinkedIn.

**Capabilities built:**
- FastAPI webhook server + campaign management
- Dual LLM provider (Ollama local + Anthropic cloud)
- Scout: repo discovery + scoring
- Multi-platform publishing (Reddit/Twitter/LinkedIn)
- Reddit comment monitoring (background loop, AI reply drafting, human approval)
- SQLite WAL persistence (campaigns, tracked_submissions, pending_replies, counters)
- CLI reply management (--replies list/approve/reject, --submissions)

---

### 4. Gorgon Media Engine — Autonomous AI Content System
**Repo:** `Arete-Consortium/gorgon-media-engine` (public)
**Status:** Active planning, pipelines built in marketing-engine
**What it is:** Autonomous content production system. 3 channels x 8 languages = ~480 videos/month.

**Channels:**
- Story Fire (folklore/mythology content)
- New Eden Whispers (EVE Online lore)
- Holmes Wisdom (spiritual/philosophical content)
- Timeless Clips (public domain video reimagined as Shorts)
- Hearthstone (ambient soundscapes, longform)
- Root Note (instrument spotlight Shorts)

**Architecture:** Runs on Animus Forge orchestration engine
**Pipeline code:** Built in `AreteDriver/marketing-engine` (v0.2.0, 581 tests, 89% coverage)
**Revenue model:** YouTube AdSense + channel memberships (not a SaaS product)

---

### 5. EVE Online Products
**Repos:** `Arete-Consortium/EVE_Gatekeeper`, `EVE_Quartermaster`, `EVE_Collection`, `eve_rebellion_rust`

| Product | Status | Tests | Stack |
|---------|--------|-------|-------|
| EVE_Gatekeeper | v1.4.0, roadmap complete | 2164 | FastAPI + Next.js |
| EVE_Quartermaster | Active | 116 | React Native/Expo |
| EVE_Collection | Collection repo | — | Multi-project |
| eve_rebellion_rust | v1.9.0 (archived) | 163 | Bevy/Rust |

---

### 6. Animus — Personal AI Exocortex (Future Public)
**Repo:** Currently private at `AreteDriver/animus`
**Status:** v2.0.0, 9260 tests
**What it is:** Sovereign, local-first, persistent personal AI. Belongs to the user, not a platform.
**Keep private until:** Working demo with public-facing UI exists.

---

## ANIMUS ECOSYSTEM (Engineering Context)

The three-layer architecture that powers everything:

```
+---------------------------------+
|         ANIMUS CORE             |  <- Personal exocortex / user interface
|   (identity, memory, interface) |    Repo: AreteDriver/animus (packages/core)
+---------------------------------+
|         ANIMUS FORGE            |  <- Multi-agent orchestration engine
|   (workflows, budgets, gates)   |    Repo: AreteDriver/animus (packages/forge)
+---------------------------------+
|         ANIMUS QUORUM           |  <- Agent coordination protocol
|   (intent graph, stigmergy)     |    Repo: AreteDriver/animus (packages/quorum)
+---------------------------------+
```

All three packages live in the AreteDriver/animus monorepo. Quorum is published to PyPI as `convergentAI`.

---

## TECH STACK SUMMARY

| Product | Backend | Frontend | AI | Payments |
|---------|---------|----------|----|----------|
| BenchGoblins | FastAPI, PostgreSQL, Redis | Next.js, React Native (Phase 3) | Claude API | Stripe |
| ClaudeMD Forge | Python CLI, Typer | — | — | Stripe + Gumroad |
| Herald | FastAPI, SQLite WAL | — | Ollama + Claude API | — |
| Media Engine | Python, FFmpeg, Piper TTS, Whisper | — | Claude API + Ollama | YouTube AdSense |
| EVE_Gatekeeper | FastAPI, SQLite | Next.js | — | — |
| EVE_Quartermaster | — | React Native/Expo | — | — |

---

## COMMON COMMANDS

```bash
# Python projects
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest -v --tb=short
ruff check . && ruff format .

# Git
git commit  # conventional commits: feat: fix: docs: test: chore:
gh pr create --title "..." --body "..."
gh repo edit Arete-Consortium/REPO --add-topic TOPIC
```

---

## CODING STANDARDS

- **Python**: Type hints, ruff for lint+format, pytest for tests, pyproject.toml packaging
- **TypeScript**: Strict mode, ESLint, vitest/jest
- **Tests**: 80%+ coverage target, critical paths 100%
- **Security**: No hardcoded credentials, validate inputs, dependabot + gitleaks + CodeQL on all repos
- **Naming**: snake_case (Python), camelCase (JS/TS), conventional commits

---

## REPO HYGIENE CHECKLIST

Every product repo must have:
- [ ] README.md with value prop, quickstart, pricing, feature status, architecture
- [ ] LICENSE (MIT)
- [ ] .gitignore for the stack
- [ ] GitHub Topics set
- [ ] CI workflow (lint + test + security)
- [ ] dependabot.yml
- [ ] No broken links, no placeholder pricing

---

## PRICING STANDARDS

- Always explicit — never "contact us" unless enterprise tier
- Document pricing even if not yet live
- **BenchGoblins:** Free / Pro $6-9/mo or $39/season / League $59-99/season
- **ClaudeMD Forge:** Free (PyPI) / Pro $8/mo or $69/yr / Template Packs $15-25

---

## TONE STANDARDS

- Active present tense ("BenchGoblins gives your league..." not "designed to give")
- No academic hedging ("aims to", "attempts to", "tries to")
- Write for the customer, not the engineer (except in technical docs)
- Pricing must be explicit — never "contact us" unless enterprise tier

---

## PRIORITY ORDER

ClaudeMD Forge -> BenchGoblins -> Herald -> Media Engine

ClaudeMD Forge generates revenue first, which funds BenchGoblins dev time.
Herald promotes releases automatically. Media Engine runs in parallel but is lowest immediate priority.

---

## WHAT NOT TO DO

- Don't move Animus to Consortium yet — no public-facing demo
- Don't create repos without README.md, LICENSE, and .gitignore
- Don't list AreteDriver private repos in Consortium READMEs
- Don't use placeholder pricing ("TBD", "contact us") — use real numbers or omit
- Don't lose the "league-centric" positioning on BenchGoblins — that's the differentiator
- Don't commit secrets, API keys, or credentials
- Don't skip tests for new code

---

## GIT CONVENTIONS

- Commit messages: `feat:`, `fix:`, `docs:`, `test:`, `chore:`, `refactor:`
- Branch naming: `feat/description`, `fix/description`
- Run `pytest && ruff check . && ruff format --check .` before pushing
- Tag releases: `v1.2.3` (semantic versioning)

---

## DEPENDENCIES & INFRASTRUCTURE

- **CI**: GitHub Actions on all repos
- **Security**: Dependabot, gitleaks, CodeQL, secret scanning + push protection (org defaults enabled)
- **Orchestration engine**: AreteDriver/animus (Core + Forge + Quorum)
- **Hosting**: Fly.io (BenchGoblins API), Vercel (BenchGoblins web), YouTube (Media Engine)

---

*Last updated: 2026-02-20*
