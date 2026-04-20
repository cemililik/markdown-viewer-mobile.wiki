# Tech Stack

Source of truth is [`pubspec.yaml`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/pubspec.yaml) — this page restates the headline choices. Drift is a documentation defect; raise a PR.

## Targets

| Platform | Min | Target |
|---|---|---|
| iOS / iPadOS | **14.0** | 17.x |
| Android | **API 26** | **API 35** |
| Dart SDK | `>=3.7.0 <4.0.0` | — |
| Flutter | `≥ 3.41.0` | CI pins `3.41.4` |

Xcode SDK pinned via `maxim-lobanov/setup-xcode@v1.7.0` at CI time to satisfy ITMS-90725.

## Core libraries

| Concern | Package | Version | ADR |
|---|---|---|---|
| State + DI | `flutter_riverpod` / `riverpod_annotation` | ^3.2.1 / ^4.0.2 | [0002](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0002-state-management-riverpod.md), [0013](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0013-codegen-ecosystem-alignment.md) |
| Navigation | `go_router` | ^14.6.2 | [0003](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0003-navigation-go-router.md) |
| Markdown parse / render | `markdown` + `markdown_widget` | ^7.2.2 / ^2.3.2+8 | [0004](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0004-markdown-rendering.md) |
| Syntax highlighting | `re_highlight` + `flutter_highlighting` | — | — |
| Mermaid sandbox | `flutter_inappwebview` | ^6.1.5 | [0005](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0005-mermaid-rendering.md) |
| Math | `flutter_math_fork` | ^0.7.3 | [0006](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0006-math-rendering.md) |
| Local DB | `drift` | ^2.21.0 | [0007](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0007-local-storage.md) |
| Network (repo_sync only) | `dio` | ^5.7.0 | [0011](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0011-network-access-policy.md) |
| Secrets | `flutter_secure_storage` | ^9.2.2 | [0012](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0012-document-sync-architecture.md) |
| Crash reporting | `sentry_flutter` | ^9.0.0 | [0014](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0014-logging-and-observability.md) |
| PDF export | `pdf` + `printing` | — | — |
| Share sheet | `share_plus` | — | — |
| Material 3 dynamic color | `dynamic_color` | — | [0008](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0008-theming-material3.md) |
| Codegen | `freezed_annotation` + `build_runner` | ^3.1.0 / ^2.13.1 | — |

`custom_lint` + `riverpod_lint` are intentionally **not** present. They were removed when the analyzer version split against Flutter's bundled version made them unresolvable. Conditions for reinstatement are tracked in [`ADR-0013`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0013-codegen-ecosystem-alignment.md).

## Test + CI

- `mocktail` ^1.0.4 — no `mockito` (codegen overhead).
- `alchemist` ^0.12.1 — golden images, platform-variant naming, CI / macOS bucketed.
- `flutter_lints` ^5.0.0 as the baseline analyzer rule set.
- GitHub Actions workflows pin every third-party action to a full-length commit SHA (tags are mutable → supply-chain risk).
- Versioning is SemVer derived from the git tag that triggered `release.yml`; see [[Release-Process]].

> Source: [`pubspec.yaml`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/pubspec.yaml) · [`docs/tech-stack.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/tech-stack.md)
