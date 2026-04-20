# Roadmap

The full phase graph with per-slice detail lives in
[`docs/roadmap.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/roadmap.md).
This page is the short version.

## Ship log

| Release | Date | Theme |
|---|---|---|
| **v1.0.0** | 2026-04-17 | First public release — Phases 0–5 complete; 128-finding code review + security review + leak_tracker integration all closed. |
| **v1.0.1** | 2026-04-17 | TOC + anchor-link fixes; cross-file markdown links; obfuscation + R8 on release builds. |
| **v1.0.2** | 2026-04-18 | AirDrop / Open-In routing regression; iPad pipe-table + inline-math crash; default-handler onboarding page on Android. |
| **v1.1.0** | 2026-04-19 | Library-wide content search, pull-to-refresh on every source, Mermaid fullscreen. |
| **v1.2.0** | 2026-04-20 | Hardening closeout — 134-finding triple-review batch + mermaid dark-mode fixes. Planned as the final active-development iteration. |

## Phase map

- **Phases 0–5** — Foundation → MVP Rendering → Block Polish → Reading UX → Platform Integration → Repo Sync → Hardening & Release. Shipped as v1.0.
- **Phase 6** — Library depth & diagram ergonomics. Shipped as v1.1.
- **Phase 7** — Hardening closeout (security / perf / review follow-ups + mermaid dark-mode). Shipped as v1.2.

## What v1.2 actually closed

| Category | Sample |
|---|---|
| Security high / medium | Android `allowBackup=false`, network-security-config, iOS Keychain `first_unlock_this_device`, redirect `Authorization` strip, Sentry `beforeBreadcrumb` / `beforeSend` PII redaction, DSN host validation, mermaid CSP tightening, `receive_sharing_intent` removed, screen-capture guard on PAT entry. |
| Performance | Drift v2 migration (etag column + secondary indices), 5xx retry with exponential backoff, isolate gating for markdown parse > 200 KB, post-frame mermaid prewarm, ImageProvider-backed mermaid LRU. |
| Correctness | Mermaid ER + gitgraph dark-mode fills, Turkish case-folded content-search offsets, content-search race + stop-signal, folder-cache protected against self-eviction, onboarding Reduce-Motion parity. |

## Post-v1 candidates (not scheduled)

- Full TalkBack + VoiceOver end-to-end audit.
- Additional sync providers (GitLab / Bitbucket / Gitea).
- Cloud providers (Google Drive / iCloud).
- HarmonyOS native build.
- Presentation mode.
- Reading progress sync across devices.
- Plugin system for custom block renderers.
- Swipe between adjacent files.
- Share-intent import handling (was dropped with `receive_sharing_intent`).
- AMOLED true-black dark variant.
- Tablet two-pane layout.

Because v1.2 is planned as the final active iteration, these are **candidates** — not queued work.

> Source: [`docs/roadmap.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/roadmap.md) · Changelog: [`CHANGELOG.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/CHANGELOG.md)
