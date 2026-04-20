# Architectural Decision Records (ADRs)

14 accepted ADRs under [`docs/decisions/`](https://github.com/cemililik/markdown-viewer-mobile/tree/main/docs/decisions). Reduced MADR format — each one is short.

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Accepted
    Proposed --> Rejected
    Accepted --> Deprecated : no replacement
    Accepted --> Superseded : new ADR replaces
    Rejected --> [*]
    Deprecated --> [*]
    Superseded --> [*]
```

Accepted ADRs are never edited except to flip status. A new decision supersedes via a new ADR that references the old one.

## The record

| # | Title | Status | Summary |
|---|---|---|---|
| [**0001**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0001-framework-flutter.md) | Framework: Flutter | Accepted | Picked Flutter for shared rendering across iOS + Android with a single code path. |
| [**0002**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0002-state-management-riverpod.md) | State management: Riverpod | Accepted | Riverpod for DI + reactive state, compile-time safety over runtime lookup. (Updated by 0013.) |
| [**0003**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0003-navigation-go-router.md) | Navigation: go_router | Accepted | URL-driven nested routes + deep links. |
| [**0004**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0004-markdown-rendering.md) | Markdown rendering | Accepted | `markdown` (parser) + `markdown_widget` (renderer) + custom block syntaxes for mermaid / math. |
| [**0005**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0005-mermaid-rendering.md) | Mermaid rendering | Accepted | Sandbox `flutter_inappwebview` + native screenshot (SVG → PNG), LRU cache, strict CSP. |
| [**0006**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0006-math-rendering.md) | Math rendering | Accepted | `flutter_math_fork` for inline + display, `_IntrinsicSafe` wrap for pipe-table cells. |
| [**0007**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0007-local-storage.md) | Local storage | Accepted | `drift` for structured sync metadata, `shared_preferences` for settings, `flutter_secure_storage` for PAT. |
| [**0008**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0008-theming-material3.md) | Theming: Material 3 + dynamic color | Accepted | Light / Dark / Sepia + Material You on Android 12+. |
| [**0009**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0009-platform-scope.md) | Platform scope | Accepted | iOS + Android only. No desktop / web / HarmonyOS native. |
| [**0010**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0010-testing-strategy.md) | Testing strategy | Accepted | Layered — unit + widget + golden + integration. Coverage floor is a hard merge gate. |
| [**0011**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0011-network-access-policy.md) | Network access policy | Accepted | Network **only** inside `repo_sync`, **only** on explicit user action, **only** against the host allow-list. |
| [**0012**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0012-document-sync-architecture.md) | Document sync architecture | Accepted | GitHub Trees API for discovery + raw downloads for content; SHA-based incremental; PAT in Keychain / Keystore. |
| [**0013**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0013-codegen-ecosystem-alignment.md) | Codegen alignment | Accepted | Riverpod 3.x + Freezed 3.x + build_runner 2.x pinned to Flutter 3.41's analyzer. (Updates 0002.) |
| [**0014**](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0014-logging-and-observability.md) | Logging & observability | Accepted | `logger` package + structured release format; Sentry consent-gated with `beforeBreadcrumb` / `beforeSend` PII redaction. |

## Writing a new ADR

Use the template at [`docs/decisions/README.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/README.md). Sections are fixed: Status, Date, Deciders, Context, Decision, Consequences (Positive / Negative), Alternatives Considered.

A new architectural decision is required when:

- A new top-level dependency is added.
- An existing layer boundary moves.
- A security / privacy / platform scope contract changes.
- A decision supersedes or deprecates an accepted ADR.

See [[Contributing]] for the PR flow.
