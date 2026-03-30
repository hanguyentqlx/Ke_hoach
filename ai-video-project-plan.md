# AI Video Automation Project Plan

## 0. Mục tiêu tổng quát
Web app multi-tenant cho phép người dùng nhập kịch bản (Mode A) hoặc mô tả ý tưởng (Mode B), pipeline AI xử lý thành video (scene + voice) và tự động đăng mạng xã hội. Tận dụng Fal IndexTTS2, Alibaba Bailian TTS, các API video (Sora/Kling/Runway). Client có thể tự render để giảm tải server.

## 1. Stack chính
- Frontend: Next.js 15, React 19, Tailwind v4, NextAuth.
- Backend: Next.js API routes + Node workers.
- DB: MySQL + Prisma.
- Queue: Redis + BullMQ.
- Storage: MinIO/S3.
- Auth: NextAuth.
- External: OpenAI GPT-4.1/4o, Fal IndexTTS2, Bailian QwenTTS, AI video APIs, AI music.
- Client render: FFmpeg.wasm / WebCodecs.
- Publish connectors: TikTok, YouTube, Facebook Reels.

## 2. Data Model (Prisma)
- User, Project (mode, status, platform, language, durationHint).
- ProjectIdea / ProjectScript (Mode B input vs final script).
- Scene, StoryboardPanel, VoiceLine.
- GeneratedAsset (video/image/audio/music).
- RenderManifest (JSON timeline).
- PublishTarget (OAuth tokens).
- Task, TaskLog for queue tracking.

## 3. Workflow Pipeline
1. **Project creation**: user chọn Mode A hoặc B, lưu Project, enqueue Task `LLM_ANALYSIS`.
2. **LLM Analysis/Generation**: parse script (Mode A) hoặc sinh script (Mode B); tạo Scene, VoiceLine, StoryboardPanel. Spawn SceneGen + VoiceGen tasks.
3. **Scene Generation**: worker gọi API (Sora/Kling/Runway) hoặc tạo image fallback; lưu GeneratedAsset.
4. **Voice Generation**: worker dùng Fal IndexTTS2 hoặc Bailian QwenTTS, lưu audio + duration.
5. **Music/SFX** (optional) qua AI music API.
6. **Manifest Builder**: combine asset + voice line thành RenderManifest JSON (timeline, subtitles, transitions).
7. **Rendering**: default client-side (FFmpeg.wasm) => download assets, encode, upload final video; server fallback worker nếu user yêu cầu.
8. **Publishing**: user connect TikTok/YouTube/FB; Publish worker upload video + metadata, log status.

## 4. Frontend UX
- Dashboard hiển thị project status, progress per stage.
- Detail page: preview scenes, re-gen buttons, render instructions (client vs server).
- Publish page: connect social accounts, schedule uploads, view history.
- Settings: API key manager, voice binding per character, quotas.

## 5. Queue & Worker Mapping
| Queue        | Worker               | Nhiệm vụ |
|--------------|----------------------|----------|
| analysisQueue| LLMAnalysisWorker    | Sinh/parse script, tạo scene & voice lines |
| sceneQueue   | SceneGenerationWorker| Tạo video/image asset cho mỗi scene |
| voiceQueue   | VoiceGenerationWorker| Sinh audio thoại |
| musicQueue   | MusicGenerationWorker| Sinh nhạc nền (optional) |
| manifestQueue| ManifestBuilderWorker| Ghép asset thành manifest |
| renderQueue  | RenderWorker         | Render server (fallback) |
| publishQueue | PublishWorker        | Upload lên các mạng xã hội |

## 6. Security & Multi-tenant
- API keys mã hóa per user, signed URL cho asset.
- Rate limit theo user/quota, RBAC.
- Monitor queue depth, provider errors, cost tracking.

## 7. Client Render Flow
- Manifest JSON (scenes, assets, voice tracks, subtitles, BGM, transitions).
- Frontend fetch manifest, download assets (signed URLs), nạp vào FFmpeg.wasm MemoryFS.
- Lệnh FFmpeg: mix clip + audio, concat scenes, overlay subtitles.
- Upload final video via signed PUT, update Project.status.

## 8. API Endpoints
- `POST /api/projects` tạo project.
- `GET /api/projects/:id` chi tiết + manifest link.
- `POST /api/projects/:id/regenerate-scene`.
- `POST /api/projects/:id/submit-render` (client upload final video metadata).
- `POST /api/publish/:id` schedule upload.
- `POST /api/oauth/connect/:platform` kết nối social.

## 9. Timeline (4 sprint)
1. Sprint 1: UI creation + schema + analysis queue.
2. Sprint 2: Voice + scene generation integration.
3. Sprint 3: Manifest builder + client render + server fallback.
4. Sprint 4: Publish connectors, monitoring, multi-user polish.

## 10. Testing & Deployment
- Unit + integration tests, Playwright UI tests.
- Metrics/logging per worker.
- Dev via Docker Compose; prod: containers (Next app + workers), managed MySQL/Redis/S3.

## 11. Key Notes
- Default render on client to giảm tải server, fallback server render.
- Project supports 2 nhập liệu: script & idea.
- Auto publish with scheduling & logging.
- Expandable to multi-language, billing, template store.
