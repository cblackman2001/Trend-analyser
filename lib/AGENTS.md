# TrendScope — lib/ Agent Context
# Save this file as: lib/AGENTS.md

## Your job
You own lib/sociavault.ts and lib/cron-guard.ts.
You also own app/api/cron/fetch-tiktok/ and app/api/cron/fetch-twitter/.
Do NOT touch lib/auth.ts, lib/tier-check.ts, or middleware.ts.

## lib/sociavault.ts — required exports

type TikTokPost = {
  aweme_id: string
  desc: string
  author: { unique_id: string; region?: string }
  statistics: { play_count: number; digg_count: number; share_count: number; comment_count: number }
  create_time: number  // Unix timestamp
}

type TwitterTweet = {
  id_str: string
  full_text: string
  created_at: string  // RFC 2822
  user: { screen_name: string; location?: string }
  favorite_count: number
  retweet_count: number
  reply_count?: number
  views_count?: number
}

export async function tiktokSearchHashtag(hashtag: string, cursor?: string)
  → Promise<{ aweme_list: TikTokPost[]; has_more: boolean; cursor?: string }>
  → GET https://api.sociavault.com/v1/scrape/tiktok/search-hashtag?hashtag={hashtag}
  → Auth: Authorization: Bearer <decrypted key from ApiKey where service='sociavault'>

export async function twitterSearch(query: string, cursor?: string)
  → Promise<{ tweets: TwitterTweet[]; has_more: boolean; cursor?: string }>
  → GET https://api.sociavault.com/v1/scrape/twitter/search?query={query}
  → Auth: Authorization: Bearer <decrypted key>

Both functions: throw typed error { platform, status, message } on 4xx/5xx.

## lib/cron-guard.ts — required export

export async function shouldRun(platform: string)
  → Promise<{ run: boolean; reason?: 'disabled' | 'not_due' }>
  Logic:
  1. Find PlatformSetting where platform = arg.
  2. Not found or isEnabled=false → { run: false, reason: 'disabled' }
  3. Find last FetchLog where platform=arg AND status='success'.
  4. None found → { run: true }  (first run, always go)
  5. lastCompletedAt + fetchIntervalHours*3600000ms > Date.now() → { run: false, reason: 'not_due' }
  6. Else → { run: true }

## Cron endpoint pattern (both TikTok and Twitter follow this exactly)

1. Check header: if request.headers.get('Authorization') !== `Bearer ${process.env.CRON_SECRET}` → return 401
2. const { run, reason } = await shouldRun('tiktok')  // or 'twitter'
   if (!run) return Response.json({ skipped: true, reason }, { status: 200 })
3. Write FetchLog { platform, status: 'running', startedAt: new Date() }
4. Get active Topics where platforms[] includes this platform
5. For each topic: get TopicHashtag[] where platform = this platform
6. For each term: switch (term.fetchMode) {
     case 'HASHTAG': ... call API ... break
     default: console.warn('unimplemented fetchMode', term.fetchMode); continue
   }
7. For each API result: const postedAt = ...parse timestamp...
   if (postedAt < new Date(Date.now() - 24*60*60*1000)) continue  // skip old posts
   prisma.post.upsert({ where: { platformPostId_topicId: {...} }, ... })
   prisma.postMetric.create({ ... })
8. Update FetchLog { status: 'success', completedAt: new Date(), postsFetched: count }
9. On any error: update FetchLog { status: 'error', errorMessage: err.message }

## TikTok field mapping
platformPostId = aweme_id
authorHandle   = author.unique_id
caption        = desc
creatorCountry = author.region ?? null
postedAt       = new Date(create_time * 1000)
views          = statistics.play_count
likes          = statistics.digg_count
reposts        = statistics.share_count
comments       = statistics.comment_count

## Twitter field mapping
platformPostId = id_str
authorHandle   = user.screen_name
caption        = full_text
creatorCountry = user.location ?? null  // freeform string — store as-is
postedAt       = new Date(created_at)   // Date constructor handles RFC 2822
views          = views_count ?? 0
likes          = favorite_count
reposts        = retweet_count
comments       = reply_count ?? 0

## Do not touch
lib/auth.ts, lib/tier-check.ts, middleware.ts
app/admin/**, app/(dashboard)/**, components/**
prisma/schema.prisma
