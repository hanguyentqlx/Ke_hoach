# AI Video Automation – Database Schema

## Entities & Relationships (Prisma-style)

```prisma
model User {
  id             String   @id @default(cuid())
  email          String   @unique
  name           String?
  plan           String   @default("free")
  apiKeys        ApiKey[]
  projects       Project[]
  publishTargets PublishTarget[]
  createdAt      DateTime @default(now())
}

model Project {
  id             String   @id @default(cuid())
  user           User     @relation(fields: [userId], references: [id])
  userId         String
  mode           ProjectMode
  status         ProjectStatus
  targetPlatform String
  language       String
  durationHint   Int?
  title          String?
  idea           ProjectIdea?
  script         ProjectScript?
  scenes         Scene[]
  voiceLines     VoiceLine[]
  manifests      RenderManifest[]
  finalAssetUrl  String?
  publishJobs    PublishJob[]
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
}

enum ProjectMode {
  SCRIPT
  IDEA
}

enum ProjectStatus {
  INIT
  ANALYZING
  GENERATING_SCENES
  GENERATING_VOICE
  BUILDING_MANIFEST
  RENDERING_CLIENT
  RENDERING_SERVER
  READY
  PUBLISHING
  PUBLISHED
  FAILED
}

model ProjectIdea {
  id        String  @id @default(cuid())
  project   Project @relation(fields: [projectId], references: [id])
  projectId String  @unique
  description String
  tone         String?
  characters   String?
  platformNotes String?
}

model ProjectScript {
  id        String  @id @default(cuid())
  project   Project @relation(fields: [projectId], references: [id])
  projectId String  @unique
  rawText   String
  processedText String?
}

model Scene {
  id          String   @id @default(cuid())
  project     Project  @relation(fields: [projectId], references: [id])
  projectId   String
  sceneIndex  Int
  description String
  lengthHint  Int?
  asset       GeneratedAsset?
  storyboardPanels StoryboardPanel[]
}

model StoryboardPanel {
  id        String @id @default(cuid())
  scene     Scene  @relation(fields: [sceneId], references: [id])
  sceneId   String
  panelIndex Int
  description String
  clipId     String?
  createdAt  DateTime @default(now())
}

model VoiceLine {
  id          String   @id @default(cuid())
  project     Project  @relation(fields: [projectId], references: [id])
  projectId   String
  scene       Scene?   @relation(fields: [sceneId], references: [id])
  sceneId     String?
  speaker     String
  content     String
  emotionStrength Float?
  emotionPrompt  String?
  matchedPanelId String?
  audioUrl      String?
  audioDuration Int?
  provider      String?
}

model GeneratedAsset {
  id        String   @id @default(cuid())
  project   Project  @relation(fields: [projectId], references: [id])
  projectId String
  scene     Scene?   @relation(fields: [sceneId], references: [id])
  sceneId   String?
  assetType AssetType
  provider  String
  url       String
  storageKey String
  duration  Int?
  metadata  Json?
  createdAt DateTime @default(now())
}

enum AssetType {
  VIDEO
  IMAGE
  AUDIO
  MUSIC
  MANIFEST
}

model RenderManifest {
  id        String   @id @default(cuid())
  project   Project  @relation(fields: [projectId], references: [id])
  projectId String
  version   Int
  content   Json
  createdAt DateTime @default(now())
}

model PublishTarget {
  id        String   @id @default(cuid())
  user      User     @relation(fields: [userId], references: [id])
  userId    String
  platform  String
  profileName String
  refreshToken String
  accessToken  String?
  expiresAt    DateTime?
  createdAt    DateTime @default(now())
}

model PublishJob {
  id          String   @id @default(cuid())
  project     Project  @relation(fields: [projectId], references: [id])
  projectId   String
  publishTarget PublishTarget @relation(fields: [publishTargetId], references: [id])
  publishTargetId String
  scheduledAt DateTime
  status      PublishStatus
  responseLog Json?
  createdAt   DateTime @default(now())
}

enum PublishStatus {
  QUEUED
  RUNNING
  SUCCESS
  FAILED
}

model Task {
  id        String   @id @default(cuid())
  project   Project  @relation(fields: [projectId], references: [id])
  projectId String
  type      TaskType
  status    TaskStatus
  payload   Json?
  attempts  Int    @default(0)
  lastError String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

enum TaskType {
  LLM_ANALYSIS
  SCENE_GENERATION
  VOICE_GENERATION
  MUSIC_GENERATION
  MANIFEST_BUILD
  RENDER_CLIENT
  RENDER_SERVER
  PUBLISH
}

enum TaskStatus {
  QUEUED
  RUNNING
  SUCCESS
  FAILED
}

model ApiKey {
  id        String   @id @default(cuid())
  user      User     @relation(fields: [userId], references: [id])
  userId    String
  provider  String
  encryptedKey String
  createdAt DateTime @default(now())
}
```

## Notes
- Relationships ensure all assets/voice lines tracked per project/user.
- `RenderManifest` content is JSON timeline consumed by client or server renderer.
- `PublishTarget` stores encrypted tokens (use KMS in production).
- `Task` allows monitoring progress per stage.
