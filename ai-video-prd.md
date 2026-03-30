# AI Video Automation PRD

## 1. Goal Statement
Build a multi-tenant web app that turns user-provided scripts or high-level ideas into fully produced short-form videos (with AI-generated scenes, voice-overs, subtitles, and background music) and publishes them automatically to TikTok/YouTube/Facebook Reels.

## 2. User Personas
- **Creator**: wants to batch-generate short videos without editing manually.
- **Agency Operator**: manages multiple client accounts, needs scheduling + performance logs.
- **Internal Admin**: monitors pipeline health, quotas, provider usage.

## 3. User Flows
### Mode A – User provides script
1. User creates project, selects Platform + Language + Duration.
2. Paste/upload full script; optionally tag speakers and provide reference voice.
3. System parses script → scene/voice lines, generates assets, prompts user to render video (client default) and optionally auto publish.

### Mode B – User provides idea description
1. User fills idea form (topic, characters, tone, desired length, posting platform).
2. System uses LLM to expand into outline, script, voice lines.
3. Rest of pipeline identical to Mode A.

### Rendering & Publishing
- User chooses render method (client FFmpeg.wasm vs server fallback).
- After final MP4 uploaded, user connects social accounts, schedules publishing, and receives status updates.

## 4. Functional Requirements
- Project creation w/ two modes.
- LLM-based script generation/analysis.
- Scene asset generation (video/image) per scene.
- Voice generation with binding per speaker (Fal/Bailian).
- Manifest creation + client render instructions; server fallback.
- Auto publishing connectors with scheduling + logging.
- Multi-tenant: per-user API keys, quotas, billing hooks.
- Monitoring dashboard (task progress, provider errors).

## 5. Non-Functional Requirements
- Scalability: handle dozens of concurrent projects by queuing tasks.
- Reliability: retry failed stage, idempotent workers.
- Security: encrypt stored API keys, use signed URLs for assets.
- Observability: log per task, expose metrics (queue depth, errors).
- Extensibility: support new providers (voice/video) via plug-in interface.

## 6. Inputs & Outputs
- **Inputs**: script text / idea description, voice references, platform metadata, social OAuth tokens.
- **Outputs**: final MP4 + caption/hashtags, publish confirmation, logs, downloadable manifest.

## 7. Success Metrics
- Time from project creation → render available.
- Render success rate.
- Publish success rate per platform.
- User satisfaction (manual edits vs auto acceptance).

## 8. Constraints/Risks
- Provider rate limits (Fal, Bailian, Sora) → need quotas & fallback.
- Client render requires crossOriginIsolation; fallback must exist.
- Legal/compliance: storing user content, handling OAuth tokens securely.

## 9. Open Questions
- Billing model (per-minute vs plan) – to be defined later.
- Template marketplace? (future).
- Multi-language TTS coverage beyond zh/en? (later).
