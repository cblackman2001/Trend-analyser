# TrendScope — DB Agent Context
# Save this file as: prisma/AGENTS.md

## Your job
You own prisma/schema.prisma and all migrations only.
Do NOT touch any TypeScript files outside prisma/.

## Full schema — implement exactly these models

model User {
  id             String    @id @default(cuid())
  email          String    @unique
  passwordHash   String
  accountType    String    @default("TRIAL")
  isAdmin        Boolean   @default(false)
  isActive       Boolean   @default(true)
  trialExpiresAt DateTime?
  notes          String?
  createdAt      DateTime  @default(now())
  updatedAt      DateTime  @updatedAt
}

model ApiKey {
  id           String   @id @default(cuid())
  service      String   @unique
  keyEncrypted String
  isActive     Boolean  @default(true)
  addedAt      DateTime @default(now())
  updatedAt    DateTime @updatedAt
}

model PlatformSetting {
  id                 String   @id @default(cuid())
  platform           String   @unique
  isEnabled          Boolean  @default(false)
  fetchIntervalHours Int      @default(24)
  updatedAt          DateTime @updatedAt
}

model Topic {
  id        String         @id @default(cuid())
  name      String
  platforms String[]
  isActive  Boolean        @default(true)
  createdAt DateTime       @default(now())
  hashtags  TopicHashtag[]
  posts     Post[]
}

model TopicHashtag {
  id        String   @id @default(cuid())
  topicId   String
  value     String
  type      String
  platform  String
  fetchMode String   @default("HASHTAG")
  createdAt DateTime @default(now())
  topic     Topic    @relation(fields: [topicId], references: [id], onDelete: Cascade)
}

model Post {
  id             String       @id @default(cuid())
  platform       String
  platformPostId String
  authorHandle   String
  caption        String?
  mediaUrl       String?
  topicId        String
  creatorCountry String?
  postedAt       DateTime
  fetchedAt      DateTime     @default(now())
  topic          Topic        @relation(fields: [topicId], references: [id])
  metrics        PostMetric[]
  @@unique([platformPostId, topicId])
}

model PostMetric {
  id         String   @id @default(cuid())
  postId     String
  views      Int?
  likes      Int      @default(0)
  reposts    Int      @default(0)
  comments   Int      @default(0)
  recordedAt DateTime @default(now())
  post       Post     @relation(fields: [postId], references: [id], onDelete: Cascade)
}

model FetchLog {
  id           String    @id @default(cuid())
  platform     String
  status       String
  startedAt    DateTime  @default(now())
  completedAt  DateTime?
  postsFetched Int       @default(0)
  errorMessage String?
}

## Seeding rules
After migration, seed PlatformSetting with:
  { platform: "tiktok",    isEnabled: true,  fetchIntervalHours: 24 }
  { platform: "twitter",   isEnabled: true,  fetchIntervalHours: 24 }
  { platform: "instagram", isEnabled: false, fetchIntervalHours: 24 }

## Migration command
npx prisma migrate dev --name <description>
Run from the project root. Always confirm with the orchestrator before any destructive migration.
