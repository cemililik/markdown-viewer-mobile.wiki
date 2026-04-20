# Features

> Shipped in the current release (v1.2.0). See [[Roadmap]] for the phase history and what's next.

## Rendering

- **CommonMark 0.30 + GFM** — tables, task lists, strikethrough, autolinks, footnotes.
- **Syntax-highlighted code** — 150+ languages via `re_highlight`, themed against the active `ColorScheme`.
- **Mermaid diagrams** — 12 diagram types in a sandboxed `flutter_inappwebview` with pre-warmed `HeadlessInAppWebView`, LRU-cached PNG output, dark-mode-aware theme overlay.
- **LaTeX math** — inline + block via `flutter_math_fork`, 8 000-char body cap as a TeX-bomb DoS guard.
- **Admonitions** — GitHub-style `> [!NOTE | !TIP | !IMPORTANT | !WARNING | !CAUTION]` alerts.
- **Footnotes** — rendered as tap-to-open bottom sheets with bi-directional navigation.

## Reading experience

- Table of contents drawer with tap-to-jump.
- In-document search with inline highlighting (browser find-in-page style).
- Reading comfort toolbar — font scale, reading width, line height.
- Immersive scroll with auto-hide AppBar + FAB.
- Light / Dark / Sepia themes with Material 3 dynamic color.
- Keep-screen-on toggle.
- Text selection, copy, and share.
- In-document anchor links — including case-mismatch and percent-encoded forms.
- Reading-time estimate (cached per document).
- PDF export with Mermaid diagrams and math preserved.
- Mermaid fullscreen — pinch-zoom up to 10×, free pan, reset-to-identity, tap-to-toggle chrome.

## Library and sync

- Folder browser — iOS security-scoped bookmarks + Android SAF tree URIs.
- GitHub repository sync — one URL syncs an entire `.md` tree offline.
- Optional Personal Access Token stored in the platform Keychain / Keystore, scoped to `first_unlock_this_device` on iOS.
- Incremental re-sync via SHA-based change detection.
- Self-cleaning recents (entries whose backing file is gone are purged on library load).
- Cross-library full-text search — debounced 250 ms, isolate-backed `compute()` scan, 2 000 files / 50 MB aggregate cap per dispatch.
- Pull-to-refresh on every library surface (Recents, folder, synced repo).
- First-run onboarding with a pre-loaded example library.

## Platform integration

- Default `.md` handler on iOS and Android.
- Adaptive splash screens + app icons (Material You on Android 12+).
- Accessibility — semantic annotations, 44 dp touch targets, Reduce Motion honoured on every animation.
- Sentry crash reporting, opt-in + consent-gated, with PII redaction on breadcrumbs and events.

## Privacy & security headlines

- No accounts, no telemetry, no background traffic.
- PAT screen capture / mirror guard (Android `FLAG_SECURE`, iOS `UIScreen.isCaptured`).
- Network is allowed only inside the `repo_sync` feature against an allow-list (`api.github.com`, `raw.githubusercontent.com`, `*.ingest.sentry.io`), only on explicit user action.
- Android `allowBackup=false` + `data_extraction_rules.xml` — ADB / D2D transfer cannot exfiltrate private storage.
- Android `network_security_config.xml` — cleartext globally denied.
- Mermaid sandbox CSP: `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src 'none'; font-src 'none'; connect-src 'none'; base-uri 'none'; form-action 'none'`.

> Source: [`docs/features.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/features.md)
