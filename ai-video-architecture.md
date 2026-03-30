# AI Video Automation – Architecture Design

## 1. High-Level Overview
```
Browser (Next.js 15)
   └─ API Routes (Next.js server actions)
        ├─ Redis/BullMQ queues
        ├─ MySQL + Prisma ORM
        ├─ MinIO/S3 storage
        ├─ External AI services (LLM, voice, video, music)
        └─ OAuth providers (TikTok/YouTube/Facebook)

Workers (Node containers)
   ├─ analysis-worker
   ├─ scene-worker
   ├─ voice-worker
   ├─ music-worker
   ├─ manifest-worker
   ├─ render-worker (server fallback)
   └─ publish-worker
```

## 2. Components
1. **Frontend (Next.js)**
   - Project dashboard, creation wizard, render client (FFmpeg.wasm) interface.
   - Authentication via NextAuth (email/password + OAuth for social connectors).

2. **API Layer**
   - Next.js app routes handling REST/GraphQL endpoints for projects, tasks, OAuth callbacks.
   - Upload/download endpoints for assets (signed URLs to MinIO/S3).

3. **Workers**
   - Each queue processed by dedicated Node worker (BullMQ consumer), running in Docker container.
   - Workers share Prisma access but operate stateless; environment variables supply provider API keys.

4. **Storage & Queue**
   - **Redis**: persistence for BullMQ (durable tasks, retries).
   - **MySQL**: canonical state (projects, scenes, voice lines, publish info).
   - **MinIO/S3**: store generated assets (audio/video/image), manifests, final MP4.

5. **External Providers**
   - **LLM**: OpenAI GPT-4.1/4o for script analysis/generation.
   - **Voice**: Fal IndexTTS2 (requires reference audio) + Alibaba Bailian TTS (voiceId).
   - **Video**: Sora/Kling/Runway (REST/Websocket). Fallback to AI image + motion.
   - **Music**: optional API (Suno, Aiva, etc.)

6. **Publishing**
   - OAuth tokens stored encrypted (per platform).
   - Worker uses provider SDK/REST to upload videos with metadata.

## 3. Deployment
- **Docker Compose (dev)**: Next app, workers, Redis, MySQL, MinIO.
- **Prod**: containerized components (e.g., Kubernetes). Next app & workers horizontally scalable; Redis/MySQL managed services; object storage (S3) managed.
- **CI/CD**: pipeline tests + builds Docker images, deploy via GitOps or orchestrator.

## 4. Security
- Secrets via environment variables or secret manager.
- API keys per user encrypted using KMS.
- HTTPS enforced; CORS locked to allowed origins.
- Signed URLs for asset download/upload (time-limited).

## 5. Monitoring
- Central logging (e.g., Loki) with structured logs from workers.
- Metrics: queue depth, job duration, failure counts, provider call rates.
- Alerts on repeated failures / provider quota exhaustion.

## 6. Scalability & Fault Tolerance
- Each worker type can scale independently based on queue size.
- BullMQ with backoff/retried tasks ensures resilience.
- Use circuit-breaking for external API errors; fallback to alternative providers when possible.

## 7. Client Rendering Architecture
- Frontend hosts FFmpeg.wasm in Web Worker, requires crossOriginIsolation.
- Asset fetch via signed URLs; stored in in-memory FS (IDB for large files).
- Provide progress UI + ability to resume/refresh manifest if assets updated.
- Server render worker uses FFmpeg CLI for users who can’t render client-side.

## 8. Future Extensions
- Add microservices (Go/Rust) for certain heavy workloads.
- Auto-scaling based on queue metrics.
- Template marketplace service (reuse scenes/presets).
