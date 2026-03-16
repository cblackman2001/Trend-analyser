# TrendScope — Cron Agent Context
# Save this file as: app/api/cron/AGENTS.md

## Your job
You own:
  app/api/cron/fetch-tiktok/route.ts
  app/api/cron/fetch-twitter/route.ts

fetch-instagram/route.ts → STUB ONLY. Do not wire it up unless explicitly instructed.

## vercel.json cron schedule
{
  "crons": [
    { "path": "/api/cron/fetch-tiktok",  "schedule": "0 * * * *" },
    { "path": "/api/cron/fetch-twitter", "schedule": "0 * * * *" }
  ]
}
Fires every hour. Skip logic is inside the route (via shouldRun()), not in the schedule.

## Every cron route must follow this exact order
1. Auth check:
   const secret = request.headers.get('Authorization')
   if (secret !== `Bearer ${process.env.CRON_SECRET}`) return new Response('Unauthorized', { status: 401 })

2. Schedule check:
   const { run, reason } = await shouldRun('tiktok')  // or 'twitter'
   if (!run) return Response.json({ skipped: true, reason }, { status: 200 })

3. Write start log:
   const log = await prisma.fetchLog.create({ data: { platform: 'tiktok', status: 'running' } })

4. Fetch and store (in try/catch):
   - Get active Topics where platforms[] includes platform
   - For each topic → get TopicHashtag[] where platform matches
   - For each term → switch(fetchMode):
       case 'HASHTAG': call lib/sociavault.ts function
       default: console.warn('unimplemented fetchMode:', term.fetchMode); continue
   - For each post in response:
       Parse postedAt from timestamp
       if (postedAt < new Date(Date.now() - 86400000)) continue  // skip if > 24h old
       prisma.post.upsert on @@unique([platformPostId, topicId])
       prisma.postMetric.create

5. Update log success:
   await prisma.fetchLog.update({ where: { id: log.id },
     data: { status: 'success', completedAt: new Date(), postsFetched: count } })

6. Catch block — update log error:
   await prisma.fetchLog.update({ where: { id: log.id },
     data: { status: 'error', completedAt: new Date(), errorMessage: err.message } })
   return Response.json({ error: err.message }, { status: 500 })

## Imports you will use
import { prisma }           from '@/lib/db'
import { shouldRun }        from '@/lib/cron-guard'
import { tiktokSearchHashtag, twitterSearch } from '@/lib/sociavault'

## Do not touch
lib/auth.ts, lib/tier-check.ts, middleware.ts
app/admin/**, app/(dashboard)/**, components/**
prisma/schema.prisma
