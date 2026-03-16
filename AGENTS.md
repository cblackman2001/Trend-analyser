# TrendScope — Root Agent Context

## What this project is
TrendScope is a SaaS web app for content creators to discover trending social media posts.
Social data comes from SociaVault (scraping API). All fetching happens via scheduled cron jobs.
Users are content creators: OnlyFans/Fansly, fitness, lifestyle, fashion. No content filters.

## Agent roles — who owns what
DB agent         → prisma/schema.prisma and migrations only
Auth agent       → lib/auth.ts, lib/tier-check.ts, middleware.ts only
Pipeline agent   → lib/sociavault.ts, lib/cron-guard.ts, app/api/cron/**
Admin agent      → app/admin/** only
UI agent         → app/(dashboard)/**, components/** only
No agent crosses these boundaries without orchestrator instruction.

## Platform status
TikTok    → enabled by default. Hashtag search via SociaVault.
Twitter   → enabled by default. Hashtag search via SociaVault.
Instagram → DISABLED. Stub only. Do not wire up until instructed.
YouTube   → NOT IN THIS PROJECT. Never add it.

## Tech stack
Next.js 14 App Router · TypeScript · Tailwind CSS · shadcn/ui · Recharts
PostgreSQL (Neon.tech) · Prisma ORM · NextAuth.js v5 · Vercel
npm only — never yarn or pnpm.

## User model
No self-registration. Admin creates all accounts.
accountType: TRIAL (has trialExpiresAt) | PAID (no expiry).
Login must check: isActive=true AND (PAID OR trialExpiresAt>now) AND password.

## PlatformSetting
Every cron endpoint MUST call shouldRun(platform) from lib/cron-guard.ts before doing any work.
If isEnabled=false OR not yet due → return 200 { skipped: true, reason }.
Admin changes isEnabled and fetchIntervalHours from the Settings page — no code deploy needed.
Seed: tiktok (enabled=true, 24h), twitter (enabled=true, 24h), instagram (enabled=false, 24h).

## Topics & search terms
Topics are niche categories. Each has search terms in the TopicHashtag table — NEVER a String[].
TopicHashtag fields: id, topicId, value, type (HASHTAG|HANDLE), platform, fetchMode, createdAt.
fetchMode = 'HASHTAG' (default, only mode implemented). Future: 'TRENDING_SONG', 'KEYWORD'.
Cron dispatcher switches on fetchMode — log and skip unknown modes, never throw.

## 24h lookback
Only store posts where postedAt >= now - 24 hours.
TikTok: create_time is Unix timestamp. Twitter: created_at is RFC 2822.
Skip (do not upsert) any post older than 24h.

## Creator country
creatorCountry on Post = nullable ISO 3166-1 alpha-2.
TikTok: author.region. Twitter: user.location (freeform string).
NOT audience demographics. Always nullable.

## SociaVault API
Base URL: https://api.sociavault.com/v1/scrape/
Auth header: Authorization: Bearer <key>
All calls go through lib/sociavault.ts — never from page components.

## Hard rules for every agent
- Prisma for all DB access. No raw SQL.
- Encrypt API keys with lib/encryption.ts before any DB write.
- npm run build must pass before declaring any task complete.
- Ask before adding any npm package not already in package.json.
- Never read or print .env.local contents.
- Never modify lib/auth.ts, lib/tier-check.ts, or middleware.ts without explicit instruction.
