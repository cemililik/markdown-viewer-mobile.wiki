# Standards

13 binding documents under [`docs/standards/`](https://github.com/cemililik/markdown-viewer-mobile/tree/main/docs/standards). Not suggestions — enforced by lint, pre-commit hooks, PR review, and CI.

## Quick reference

| Standard | One-line summary | Source |
|---|---|---|
| **Coding** | Modern Dart idioms, no implicit dynamic, null-safety strict, no emoji in code or docs unless the user asks. | [`coding-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/coding-standards.md) |
| **Naming** | `lowerCamelCase` identifiers, `snake_case` file paths, feature-first; public API via `<feature>.dart` barrel. | [`naming-conventions.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/naming-conventions.md) |
| **Architecture** | Domain → Application → Data → Presentation direction; Data implements Domain ports; no `package:flutter/*` in Domain. | [`architecture-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/architecture-standards.md) |
| **Error handling** | Sealed `Failure` hierarchy in Domain; boundaries map exceptions → failures; `log-and-drop` helper at the 9 disk-write sites. | [`error-handling-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/error-handling-standards.md) |
| **Testing** | Unit + widget + golden + integration. Coverage floor 80 % overall / 95 % domain. `leak_tracker` globally on. | [`testing-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/testing-standards.md) |
| **Code review** | Every PR needs CI green + no unresolved threads; review bar is this standards set. | [`code-review-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/code-review-standards.md) |
| **Documentation** | English only; Dartdoc on every public API; comments explain **why**, not what. | [`documentation-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/documentation-standards.md) |
| **Git workflow** | Conventional Commits, one batch per commit, `--no-verify` forbidden, `main` is owner-gated. | [`git-workflow-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/git-workflow-standards.md) |
| **Security** | Network only in `repo_sync` against an allow-list. Zero telemetry. Mermaid CSP `default-src 'none'`. PAT in Keychain only. | [`security-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/security-standards.md) |
| **Performance** | 200 ms parse budget, 150 ms build budget, 800 ms mermaid budget, isolate for > 200 KB markdown. | [`performance-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/performance-standards.md) |
| **Accessibility** | 44 dp touch targets, semantic annotations, Reduce Motion honoured, system font scale honoured. | [`accessibility-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/accessibility-standards.md) |
| **Localization** | `app_en.arb` is the source of truth; `app_<locale>.arb` must mirror every key + `@key` description. Pre-commit parity check. | [`localization-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/localization-standards.md) |
| **Observability** | Logger with `ProductionFilter` + `LogfmtPrinter` in release; Sentry consent-gated + PII-redacted. | [`observability-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/observability-standards.md) |

## How the standards are enforced

- **Pre-commit hook** (`tool/install-hooks.sh`) — `dart format`, `flutter analyze`, ARB parity, partial-stage guard.
- **CI** (`.github/workflows/ci.yml`) — `Lint, analyze, test` + platform builds, all required on `main`.
- **Branch protection** — merge blocked until CI green + reviews resolved.
- **AI agents** — `CLAUDE.md` at repo root consults each standard by link; `.claude/skills/standards-check` cross-checks output.

## Changing a standard

1. PR updates the standard doc.
2. Add a short ADR if the change is multi-area or hard to reverse ([[ADR-Index]]).
3. Needs ≥ 1 human maintainer approval.

> Source: [`docs/standards/`](https://github.com/cemililik/markdown-viewer-mobile/tree/main/docs/standards)
