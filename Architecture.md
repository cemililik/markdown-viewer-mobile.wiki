# Architecture

**Clean architecture**, feature-first, Riverpod wiring, strict layer direction. This page is the contributor's cheat sheet; the full rationale is in [`docs/architecture.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/architecture.md).

## The four layers

```
Presentation → Application → Domain
                                 ↑
                           Data implements Domain ports
```

| Layer | May import | Must never import |
|---|---|---|
| **Domain** | Pure Dart only | `package:flutter/*`, any Data code |
| **Application** | Riverpod, `compute`, `markdown` | Flutter widgets, `lib/features/*/data/` directly |
| **Data** | Platform packages, plugins, Flutter for codegen | Presentation |
| **Presentation** | Flutter, Application providers, Domain types | Data |

Cross-feature imports go through each feature's `<name>.dart` barrel file — never reach into `features/<other>/domain/...` directly.

## The Riverpod rule

Wiring always flows through providers — widgets `ref.watch`, never new-up a repository. The **composition root** is `main.dart` where concrete `Data` implementations are bound to `Application` ports via `ProviderScope(overrides: [...])`.

## Feature map

| Feature | Responsibility |
|---|---|
| `viewer` | Markdown → widget tree, TOC, in-doc search, mermaid renderer port, PDF export |
| `library` | Recents, folders (iOS SAF bookmark / Android tree URI), cross-library content search |
| `repo_sync` | The **only** HTTP surface in the app — GitHub Trees API + raw file downloads, Drift-backed mirror, PAT storage |
| `settings` | Theme / font / language / reading width persistence |
| `onboarding` | Three-page first-run + version-bump flow |
| `file_open` | AirDrop / Open-In / default-handler incoming file stream |
| `default_handler` | Android "Open by default" settings deep-link |
| `observability` | Sentry consent + init, `beforeBreadcrumb` / `beforeSend` PII redaction |
| `viewer/diagram_fullscreen` | Pinch-zoom mermaid route (shipped v1.1) |

## Concurrency model

- **Parse** — markdown documents > 200 KB get routed through `compute()`.
- **Mermaid** — one pre-warmed `HeadlessInAppWebView`; render requests queued via a FIFO to guarantee single-reader ordering; LRU keyed on `sha256(themedSource + themeCss)`.
- **File I/O** — always async via `dart:io` (or native bridge for SAF / security-scoped paths).
- **Network** — `dio` with host allow-list + 5xx exponential-backoff retry interceptor; cancel on notifier disposal.

## Error model

- Domain sealed `Failure` hierarchy. Anything crossing out of Data is a `Failure`, never a raw exception.
- Application maps `try { dio.get } on DioException { throw …Failure }` at the boundary.
- Presentation shows localized strings via `context.l10n.<key>`; `Failure` → string mapping is a single helper per feature.

## Golden rule for contributors

> If a change touches more than one layer, it probably needs an ADR (see [[ADR-Index]]).

> Source: [`docs/architecture.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/architecture.md) · [`docs/standards/architecture-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/architecture-standards.md)
