# AI Video Automation – Prompting Strategy & Implementation Plan

## 1. Guiding Principles
- **Top-down planning, bottom-up coding**: always define requirements/schema/state machine before asking AI to write code.
- **Atomic tasks**: break work into small, testable units (e.g., “write BullMQ worker skeleton”, “implement FFmpeg.wasm loader”).
- **Strict context packages**: when prompting AI, include PRD excerpt + relevant schema + API contract snippet to avoid hallucinations.

## 2. Prompting Flow
1. **Boilerplate Setup**
   - Prompt: “Create Next.js 15 app with TypeScript, Tailwind, Prisma, NextAuth; include Dockerfile + docker-compose for MySQL/Redis.”
   - Validate structure before moving on.

2. **Module Context Pack**
   - For each module, prepare a mini spec: purpose, inputs, outputs, dependencies. Example pack for `SceneGenerationWorker`:
     - Excerpt from PRD + architecture.
     - Schema snippet (`Scene`, `GeneratedAsset`).
     - API contract for regenerate endpoint.
   - Feed pack + instructions to AI to generate code.

3. **State Machine Implementation**
   - Provide `ai-video-state-machine.md` subset relevant to module.
   - Prompt example: “Using the state machine definitions (ANALYZING→GENERATING…), implement a service that updates Project status based on events. Provide functions `markAnalysisSuccess`, `markSceneReady`, etc.”

4. **Testing & Validation**
   - For each module, request unit tests referencing exact schema.
   - For workflows, ask AI to produce integration test plan referencing queue events.

## 3. Prompt Templates
### Worker Template
```
Context:
- Schema excerpt: ...
- Task: Implement [WorkerName] consuming BullMQ queue [queueName].
Requirements:
1. Accept job payload {projectId, sceneId}.
2. Fetch scene via Prisma.
3. Call provider via stub function (simulate).
4. On success, update GeneratedAsset + enqueue next task.
5. Handle retries and log errors.
Provide TypeScript file with tests.
```

### API Endpoint Template
```
Context: API contract (section from ai-video-api-contracts.md).
Requirement: Implement Next.js route at /api/projects/:projectId/render.
Steps:
1. Validate session.
2. Verify manifest belongs to project.
3. Issue signed upload URL (use storage helper stub).
4. Create Task entry.
5. Return JSON {status}.
```

### Client Render Template
```
Goal: Build React hook `useClientRenderer`.
Inputs: manifest JSON, array of asset URLs.
Outputs: encode progress, final file blob, error.
Constraints: use FFmpeg.wasm via worker, support cancellation.
```

## 4. Implementation Order (Detailed)
1. **Foundation**: Next.js skeleton, Prisma schema, auth, storage helpers.
2. **Project CRUD + queue setup**: API endpoints + BullMQ config.
3. **Workers**: analysis → scene → voice → manifest → render → publish (each tested individually).
4. **Client render**: manifest viewer, FFmpeg.wasm integration, upload pipeline.
5. **Social connectors**: OAuth, publish worker, scheduling UI.
6. **Monitoring & admin UI**: task logs, retries, metrics.

## 5. QA Checklist for AI Coder
- ✅ Schema migrations run (`prisma migrate`).
- ✅ Queue names & payloads consistent across workers.
- ✅ External API keys pulled from secure config.
- ✅ Error handling includes retry/backoff.
- ✅ Unit tests for each module.
- ✅ Manifest JSON validated before render.

## 6. Future Enhancements
- Prompt packs for template marketplace, billing integration, multi-language voice support.
