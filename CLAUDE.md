# CLAUDE.md — Arete-Consortium

## Project Overview

Arete-Consortium is the product org for monetizable AI-powered tools. Separate from AreteDriver (engineering portfolio). Rule: if it has pricing, it lives here.

**Products:**
- **BenchGoblins** — League-centric AI fantasy sports decision engine (FastAPI, Next.js, Claude API, Stripe)
- **ClaudeMD Forge** — CLAUDE.md generator/auditor CLI (Python, Typer, PyPI)
- **Gorgon Media Engine** — Autonomous AI content production (3 channels, 8 languages, ~480 videos/month)
- **Animus** — Personal AI exocortex (coming — stays private at AreteDriver until demo-ready)

All products run on the **Animus engine stack** from [AreteDriver/animus](https://github.com/AreteDriver/animus) (Core + Forge + Quorum).

## Tech Stack

| Product | Backend | Frontend | AI | Payments |
|---------|---------|----------|----|----------|
| BenchGoblins | FastAPI, PostgreSQL, Redis | Next.js, React Native (Phase 3) | Claude API | Stripe |
| ClaudeMD Forge | Python CLI, Typer | — | — | Stripe + Gumroad |
| Gorgon Media Engine | Python, FFmpeg, Piper TTS, Whisper | — | Claude API | YouTube AdSense |

## Common Commands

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

## Coding Standards

- **Python**: Type hints, ruff for lint+format, pytest for tests, pyproject.toml packaging
- **TypeScript**: Strict mode, ESLint, vitest/jest
- **Tests**: 80%+ coverage target, critical paths 100%
- **Security**: No hardcoded credentials, validate inputs, dependabot + gitleaks + CodeQL on all repos
- **Naming**: snake_case (Python), camelCase (JS/TS), conventional commits

## Repo Hygiene Checklist

Every product repo must have:
- [ ] README.md with value prop, quickstart, pricing, feature status, architecture
- [ ] LICENSE (MIT)
- [ ] .gitignore for the stack
- [ ] GitHub Topics set
- [ ] CI workflow (lint + test + security)
- [ ] dependabot.yml
- [ ] No broken links, no placeholder pricing

## Pricing Standards

- Always explicit — never "contact us" unless enterprise tier
- Document pricing even if not yet live
- BenchGoblins: Free / Pro $6-9/mo or $39/season / League $59-99/season
- ClaudeMD Forge: Free (PyPI) / Pro $8/mo or $69/yr / Template Packs $15-25

## Tone Standards

- Active present tense ("BenchGoblins gives your league..." not "designed to give")
- No academic hedging ("aims to", "attempts to")
- Write for the customer, not the engineer (except technical docs)
- Sharp, confident, product-focused

## Anti-Patterns (Do NOT Do)

- Do NOT move Animus to Consortium until working demo exists
- Do NOT create repos without README, LICENSE, and .gitignore
- Do NOT reference AreteDriver private repos in Consortium READMEs
- Do NOT use placeholder pricing ("TBD", "contact us")
- Do NOT commit secrets, API keys, or credentials
- Do NOT skip tests for new code

## Git Conventions

- Commit messages: `feat:`, `fix:`, `docs:`, `test:`, `chore:`, `refactor:`
- Branch naming: `feat/description`, `fix/description`
- Run `pytest && ruff check . && ruff format --check .` before pushing
- Tag releases: `v1.2.3` (semantic versioning)

## Dependencies & Infrastructure

- **CI**: GitHub Actions on all repos
- **Security**: Dependabot, gitleaks, CodeQL, secret scanning + push protection (org defaults enabled)
- **Orchestration engine**: AreteDriver/animus (Core + Forge + Quorum)
- **Hosting**: Fly.io (BenchGoblins API), Vercel (BenchGoblins web), YouTube (Media Engine)
