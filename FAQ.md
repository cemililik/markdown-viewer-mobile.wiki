# FAQ

Quick answers — each item points at the authoritative doc.

## Product

### Does the app send anything to a server?

By default, **no**. Network is allowed only inside the `repo_sync` feature, only on explicit user action (clicking "Sync"), and only against a host allow-list (`api.github.com`, `raw.githubusercontent.com`). Crash reports to `*.ingest.sentry.io` require opt-in via **Settings → Send crash reports** and are off by default. See [`ADR-0011`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0011-network-access-policy.md) and [`ADR-0014`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0014-logging-and-observability.md).

### Where does my GitHub PAT live?

On iOS: Keychain, scoped to `first_unlock_this_device` so an attacker-extracted backup cannot unlock the token on another device. On Android: Keystore. Never persisted outside the OS-provided secure store. See [`ADR-0012`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0012-document-sync-architecture.md).

### How do I revoke the stored PAT?

Three paths — any one fully wipes it:

1. Open the sync screen → tap the clear affordance → start a sync without entering a new token.
2. Remove every synced repository (the last removal triggers `removeSyncedRepo` which wipes the PAT per the sign-out contract).
3. Revoke on GitHub (the stored copy becomes inert; the next sync surfaces an "invalid token" error).

### Why no HarmonyOS native build?

Out of scope for v1 per [`ADR-0009`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0009-platform-scope.md). HarmonyOS devices that support the Android runtime can install the Android APK.

### Will you add GitLab / Bitbucket / Gitea sync?

Not in v1.x. They're listed as **post-v1 candidates** ([[Roadmap]]), not as scheduled work.

## Contributing

### Can I push directly to `main`?

No. Direct pushes to `main` are blocked by branch protection. Every change goes through a PR that needs three CI contexts green (`Lint, analyze, test` · `Android debug build` · `iOS debug build`) and all review comments resolved.

### Why do `*.g.dart` / `*.freezed.dart` files sit in git?

Because a CI gate (`git diff --exit-code -- '*.g.dart' '*.freezed.dart'`) verifies they're up to date with their sources. If you edit a Drift table or a Riverpod annotation, run `dart run build_runner build --delete-conflicting-outputs` **before** committing.

### Do I need an ADR for every PR?

No — only when a decision moves a layer boundary, adds a top-level dependency, or changes a security / privacy / platform scope contract. Small fixes + feature work inside the existing contract need none. See [[ADR-Index]].

### Can I use `--no-verify` when a pre-commit hook fails?

No. The hook is the first line of the standards enforcement and `--no-verify` is explicitly forbidden. Investigate the root cause.

## Troubleshooting

### Mermaid diagrams render as a placeholder

You probably skipped `tool/fetch_mermaid.sh`. The bundled `mermaid.min.js` is not committed (keeps the repo size sane) and the script downloads a checksummed copy.

### Pipe tables with math crash on iPad

That was fixed in v1.0.2 by wrapping `MathView.inline` / `MathView.display` in an `_IntrinsicSafe` `RenderProxyBox`. If you still see it, you're on a pre-v1.0.2 build.

### Dark mode renders ER / gitgraph diagrams as black-on-black

Fixed in **v1.2.0** — the mermaid theme overlay now pins `rowOdd` / `rowEven` (ER) and `git0..git7` + `gitBranchLabel0..7` + `gitInv0..7` (gitgraph) to Material 3 tones, plus a JS bridge installs the per-render `themeCss` blob into a stable `<style id="__mermaid_theme__">` node. Update to v1.2+.

### The app opens a `.md` file on Android but routes to "Page Not Found"

That was the v1.0.1 regression fixed in v1.0.2. The manifest now sets `flutter_deeplinking_enabled=false` so a future Flutter SDK default cannot silently revive it.

### I pushed a `v*` tag and the release pipeline's "sitting there"

By design. `android-release` and `ios-release` both use `environment: release`, which requires an approver click before the decrypted secrets materialise. Go to the run → Approve (or Reject to abort). See [[Release-Process]].

## Where to go next

- Problem with the app? → [Open a Bug Report](https://github.com/cemililik/markdown-viewer-mobile/issues/new/choose)
- Usage question? → [Discussions](https://github.com/cemililik/markdown-viewer-mobile/discussions)
- Security issue? → [Security Advisories](https://github.com/cemililik/markdown-viewer-mobile/security/advisories) (private, never a public issue)
