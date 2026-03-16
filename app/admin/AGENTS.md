# TrendScope — Admin Agent Context
# Save this file as: app/admin/AGENTS.md

## Your job
You own app/admin/** only.
You READ from the DB via Prisma. You do NOT write lib/ files or cron routes.
If you need a schema change, tell the orchestrator — never touch prisma/schema.prisma yourself.

## Pages to build

app/admin/page.tsx
  - User counts: total, active, trial users expiring within 7 days
  - Fetch status cards per platform: last completedAt and postsFetched from fetch_logs

app/admin/users/page.tsx
  - shadcn Table of all users: email, AccountBadge, isActive toggle, trialExpiresAt, Edit button
  - Create user dialog: email, password, accountType (TRIAL|PAID), trialExpiresAt, isAdmin, notes
  - Edit user dialog: same fields + isActive toggle (immediate kill switch)
  - Hash passwords with bcryptjs on create/change

app/admin/api-keys/page.tsx
  - Single form: enter SociaVault API key (service='sociavault')
  - Encrypt with lib/encryption.ts before saving to ApiKey table
  - Show masked key if one exists (e.g. sk_live_****abc)
  - 'Test Connection' button: calls SociaVault GET /v1/credits with stored key, shows balance

app/admin/settings/page.tsx — two sections:

  SECTION A — Platform Controls
  One card per platform: TikTok, Twitter, Instagram
  Each card contains:
    - Platform name + icon/badge
    - shadcn Switch for isEnabled (reads/writes PlatformSetting.isEnabled)
    - Number input for fetchIntervalHours (min 1, default 24)
    - Save button (upserts PlatformSetting row)
    - 'Trigger Fetch Now' button → calls /api/cron/fetch-{platform} with
      Authorization: Bearer <CRON_SECRET from env> header
      Show success/error message inline
  Instagram card must show note: "Disabled — enable once Instagram credentials are configured."

  SECTION B — Topic Manager
  Topic list with Create/Edit/Delete
  Each topic: name, platform checkboxes (tiktok, twitter, instagram), search terms list
  Search terms = TopicHashtag rows
  Add term UI: text input + type toggle (Hashtag | Handle) + platform select + Add button
  Each term shows: value badge, type badge (HASHTAG=blue, HANDLE=amber), platform badge, fetchMode badge (read-only, always HASHTAG), Remove button
  Delete topic: cascades to terms via Prisma onDelete: Cascade

## shadcn components
Button, Input, Label, Table, Card, Badge, Dialog, Form, Select, Switch, Textarea
Install any not present: npx shadcn@latest add <component>

## AccountBadge component (create in components/AccountBadge.tsx)
Props: { accountType: string, trialExpiresAt?: Date | null }
PAID     → green Badge
TRIAL + expiry in future → amber Badge "TRIAL — expires X days"
TRIAL + expiry passed   → red Badge "EXPIRED"
isActive=false (pass separately) → grey Badge "INACTIVE"

## Do not touch
lib/auth.ts, lib/tier-check.ts, middleware.ts
app/api/cron/**, lib/sociavault.ts, lib/cron-guard.ts
prisma/schema.prisma
