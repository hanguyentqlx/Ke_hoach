# AI Video Automation – API Contracts

## Authentication & Session
- `POST /api/auth/signin` – handled via NextAuth (email/password or OAuth).
- `POST /api/auth/oauth/:provider/callback` – NextAuth callback for Google/etc.

## Projects
### Create Project
```
POST /api/projects
Body: {
  mode: "SCRIPT" | "IDEA",
  title?: string,
  targetPlatform: "tikok" | "youtube" | "facebook",
  language: string,
  durationHint?: number,
  scriptText?: string,        // required for SCRIPT mode
  ideaDescription?: string,   // required for IDEA mode
  ideaTone?: string,
  ideaCharacters?: string[]
}
Response: {
  projectId: string,
  status: "ANALYZING"
}
```

### Get Project Detail
```
GET /api/projects/:projectId
Response: {
  project: {
    id, mode, status, title, targetPlatform, language, durationHint,
    createdAt, updatedAt,
    scenes: [...],
    voiceLines: [...],
    finalAssetUrl?,
    manifest?: { id, version, downloadUrl }
  }
}
```

### Regenerate Scene
```
POST /api/projects/:projectId/scenes/:sceneId/regenerate
Body: { providerOverride?: string }
Response: { taskId: string, status: "QUEUED" }
```

### Submit Client Render
```
POST /api/projects/:projectId/render
Body: {
  manifestId: string,
  uploadUrl: string,
  checksum: string,
  duration: number,
  resolution: string
}
Response: { status: "PROCESSING" }
```

### Request Server Render
```
POST /api/projects/:projectId/render/server
Body: { manifestId: string }
Response: { taskId: string, status: "QUEUED" }
```

## Manifest & Assets
- `GET /api/projects/:projectId/manifest/latest` → returns JSON timeline + signed URLs for assets.
- `GET /api/assets/signed-upload` (query: `type`, `projectId`) → returns `{ uploadUrl, fileKey }` for client upload (reference audio, render output).

## Voice Binding
```
POST /api/projects/:projectId/speaker/:name/bind
Body: {
  provider: "fal" | "bailian",
  referenceAudioKey?: string,  // for fal
  voiceId?: string             // for bailian
}
Response: { speaker: string, provider, binding }
```

## Publish Targets
### Connect Platform OAuth
- `GET /api/publish/:platform/connect` – redirect to OAuth.
- `POST /api/publish/:platform/callback` – exchange tokens, store encrypted.

### Schedule Publish
```
POST /api/projects/:projectId/publish
Body: {
  publishTargetId: string,
  manifestId?: string, // optional override
  scheduledAt: string (ISO),
  captionOverrides?: string,
  visibility?: string (per platform)
}
Response: { publishJobId, status: "QUEUED" }
```

### Publish Status
```
GET /api/projects/:projectId/publish
Response: {
  jobs: [{ id, platform, scheduledAt, status, responseLog? }]
}
```

## Admin/Monitoring
- `GET /api/tasks?status=RUNNING` – list active tasks per queue.
- `POST /api/tasks/:taskId/retry`
- `GET /api/providers/usage` – aggregated provider usage for billing.

## Error Format
All endpoints return `{ error: { code, message } }` on failure.
