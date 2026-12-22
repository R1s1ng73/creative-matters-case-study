# Creative Matters — Art Studio Platform (Case Study)

**Role:** Sole full-stack developer, in partnership with the studio
**Live site:** https://www.creativematters.art
**Status:** In production, used daily by studio staff and students

## The problem

A Hong Kong art studio needed to replace manual class administration — attendance, student portfolios, onboarding, parent/student notifications — with a system staff could run without technical support, at near-zero running cost.

## What I built

### Public website (Astro 5)
- Static-first brand site (Astro SSG + MDX), verified with automated Playwright E2E tests, Lighthouse performance budgets and axe accessibility checks in CI.

### Student portal (React 19 + TypeScript + Vite + Tailwind CSS 4)
- QR-code attendance tracking, student portfolios, class management
- Firebase Auth + Firestore with role-based access control; security rules covered by unit tests (Firebase emulator)
- Excel/CSV import-export for staff workflows
- Scheduled Firestore backups with tested restore

### Automation (Cloudflare Workers)
- **Notification dispatch worker** — cron every 15 minutes, web-push delivery, Durable Objects state
- **Onboarding dispatch worker** — cron every 3 minutes, automated account provisioning workflow
- **AI assistant prototype** — serverless endpoint calling NVIDIA API (Nemotron 3.5 Lightning 30B) with Durable Objects per-client rate limiting; staged in test mode behind a feature toggle ahead of rollout

## Architecture choices

- **Serverless free-tier first:** Firebase Spark + Cloudflare Workers keep hosting cost near HK$0/month with zero server maintenance — the right trade-off for a small studio.
- **Durable Objects** provide lightweight stateful cron coordination and rate limiting without running Redis or a VM.
- **Tests as guardrails:** as a solo developer shipping with AI assistance, deterministic checks (Firestore rules unit tests, Playwright, Lighthouse, axe, GitHub Actions CI) catch regressions before users do.

## Outcome

- Live production system serving the studio's classes daily (32 active accounts across 4 classes at Dec 2026, scaling to ~100 studio users; load-tested to 500 users)
- Staff run attendance, portfolios and notifications without developer intervention
- Requirements gathered directly from studio staff; iterated based on real usage

*Client code is private; this case study describes the system at architecture level. Happy to walk through design decisions in an interview.*
