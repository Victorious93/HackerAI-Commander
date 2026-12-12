# AGENTS.md — HackerAI Companion APK (`android/`)

Victorious Framework fleet app. Coding agents read this first (android/CLAUDE.md imports it, like the root files), then [ARCHITECTURE.md](ARCHITECTURE.md) and [ROADMAP.md](ROADMAP.md). The web app at the repo root has its own rules in [../AGENTS.md](../AGENTS.md); this file covers only `android/`. Next build item: ROADMAP A1.

## What it is

`ai.hackerai.companion` (minSdk 26, target 35), the BOUND_COMPANION that DroidCommand-AI binds over AIDL (`IHackerAIService`) to run HackerAI agent tasks on the phone. It has no HTTP server. The agent logic comes from DroidCommand-AI's `core-hackerai` module, a Kotlin port of this repo's `lib/ai/subagents/`; keep the two mirrorable.

## Build and test

```bash
cd android
./gradlew :app:assembleDebug :app:testDebugUnitTest
```

CI: `.github/workflows/android.yml` runs both on changes under `android/`; `android-release.yml` builds release artifacts from a `vMAJOR.MINOR.PATCH` tag. The version comes from that tag. The debug keystore setup is in `keystore/`.

## Where things live

`app/src/main/kotlin/ai/hackerai/companion/`:
- `service/` — `HackerAIBoundService` (AIDL stub, guarded by `ai.droidcommand.permission.BIND_HACKERAI`).
- `remote/` — remote-control envelope v1.1: `RemoteCommandGate` (identity → external control → replay/TTL → policy) and `RemoteDispatcher`.
- `llm/` — `HttpLocalLlmProvider` with keys in encrypted preferences.
- `shizuku/` — local-only shell; never reachable through the envelope.
- `ui/` — Status checklist, Ask / Run task, Skills, Settings, Approvals, Help. `theme/` — VictorLaunch fleet theme client.
- Top level: `DependencyGuard`, `AgentTaskConfirmPolicy`, `PendingAgentApprovals`, `ExternalControlPrefs`, `CompanionStatus`.

## Rules for working here

- External control stays OFF by default, and a config import forces it OFF.
- Destructive envelope ops (`agent.run`, `finding.validate`, `task.cancel`) only queue for on-device Approve. `shizuku.shell` is never queued or run over the envelope. The advisory `destructive` flag never authorizes anything.
- No API key or chat history in any export, snapshot or backup.
- No inbound network listener.
- Keep `docs/MANUAL.md`, the in-app Help and ARCHITECTURE.md in step; mark unbuilt features `[Roadmap]`.
- Label claims [Certain], [Likely] or [Guessing]. Open draft PRs; no releases unless the owner asks.

---
Victorious Framework · written 2026-12-12 from the code at 4d39100
