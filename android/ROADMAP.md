# Roadmap — HackerAI Companion APK

Victorious Framework · 2026-12-12. One PR per item. Draft PRs only; no release without the owner's word.

Done so far (ARCHITECTURE.md status table plus the 2026-11-10 commits): AIDL service with async task results, dependency guard, local LLM provider, remote envelope v1.1 with gate and on-device approvals, Shizuku page, fleet theme, first-launch DCA setup, Status as a setup checklist, on-device Ask / Run task screen. 18 unit-test files cover the gate, dispatcher, approvals, runner and settings.

| # | Item | Why | Done when |
|---|---|---|---|
| A1 | Resync ARCHITECTURE.md | Its status table is dated 2026-09-30 and misses the November screens. | Table and component diagram match the code, including Ask / Run task and the setup checklist. |
| A2 | Live bind check with DroidCommand-AI | `BIND_HACKERAI` is a signature permission declared by DroidCommand-AI, so the bind only works with matching signing; nothing records a live run. | A device run of bind → `runAgentTask` → `getTaskResult` → approve flow recorded in `docs/`, with the signing setup that made it work. |
| A3 | Keep the Kotlin port in step | `core-hackerai` mirrors `lib/ai/subagents/`; drift is silent. | A check (script or test) that lists the subagent contracts and catalog entries on both sides and fails on a mismatch. |
| A4 | Notebook mode | Listed as `[Roadmap]` in the manual and Help. | Source-grounded Q&A over the user's own documents, on device, with its own Help entry. |
| A5 | Release | Release workflow exists. | Tagged release, only when the owner asks. |
