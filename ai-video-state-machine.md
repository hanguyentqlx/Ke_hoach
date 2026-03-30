# AI Video Automation – State Machine

## Project Lifecycle State Machine

### States
1. `INIT` – project newly created.
2. `ANALYZING` – LLM parsing or generating script/voice lines.
3. `GENERATING_SCENES` – scene assets being created.
4. `GENERATING_VOICE` – voice lines being synthesized.
5. `BUILDING_MANIFEST` – combining assets into render manifest.
6. `RENDERING_CLIENT` – waiting for client render submission.
7. `RENDERING_SERVER` – server-side render in progress (fallback).
8. `READY` – final video ready for publish/download.
9. `PUBLISHING` – uploading to social platforms.
10. `PUBLISHED` – publish success.
11. `FAILED` – unrecoverable error (manual intervention).

### Events & Transitions
| Current State | Event | Action | Next State |
|---------------|-------|--------|------------|
| `INIT` | `project_created` | enqueue `LLM_ANALYSIS` task | `ANALYZING` |
| `ANALYZING` | `analysis_succeeded` | enqueue scene & voice tasks | `GENERATING_SCENES` (with parallel `GENERATING_VOICE` flag) |
| `ANALYZING` | `analysis_failed` | log error, notify user, allow retry | `FAILED` |
| `GENERATING_SCENES` | `all_scenes_ready` | check voice status; if ready, enqueue manifest | `GENERATING_VOICE` or `BUILDING_MANIFEST` |
| `GENERATING_VOICE` | `all_voice_ready` | if scenes ready, enqueue manifest | `BUILDING_MANIFEST` |
| `GENERATING_*` | `generation_failed` | record failed scene/voice; allow regenerate | stays in same state / `FAILED` if unrecoverable |
| `BUILDING_MANIFEST` | `manifest_ready` | offer render options | `RENDERING_CLIENT` |
| `BUILDING_MANIFEST` | `manifest_failed` | log error, allow rebuild | `FAILED` |
| `RENDERING_CLIENT` | `client_render_submitted` | validate upload, set final asset | `READY` |
| `RENDERING_CLIENT` | `render_timeout` | offer server render fallback | `RENDERING_SERVER` |
| `RENDERING_SERVER` | `server_render_done` | store final asset | `READY` |
| `RENDERING_SERVER` | `server_render_failed` | notify user, allow retry | `FAILED` |
| `READY` | `publish_requested` | enqueue publish job(s) | `PUBLISHING` |
| `PUBLISHING` | `publish_success` | set publish log | `PUBLISHED` |
| `PUBLISHING` | `publish_failed` | log failure, allow retry | `READY` |
| `*` | `user_cancelled` | mark project cancelled | `FAILED` |

### Actions Definition
- `enqueue LLM_ANALYSIS` – adds task to `analysisQueue`.
- `enqueue SCENE/VOICE tasks` – push one task per scene/voice line to respective queues.
- `enqueue MANIFEST` – once scenes + voice ready, build manifest queue entry.
- `enqueue RENDER_SERVER` – when user requests server render or client timeout.
- `enqueue PUBLISH` – create publish job per selected target.
- `log error` – store in TaskLog, notify user.
- `notify user` – send push/email.

### Notes
- Scenes & voice generation run in parallel; state machine tracks readiness via counters/flags.
- `FAILED` state may store `failureReason` for UI display; user can trigger `analysis_retry`, `scene_regen`, etc., which transitions back to earlier states.
- Each state transition recorded in `ProjectStatusHistory` (optional) for debugging.
