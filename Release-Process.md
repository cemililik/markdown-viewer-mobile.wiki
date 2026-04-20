# Release Process

Full runbook (including secret inventory + rotation table + troubleshooting) lives in [`docs/release-process.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/release-process.md). This page is the muscle-memory version.

## Trigger

Push a **`v*` annotated tag** to `origin`. That's it.

```bash
# from main, once pubspec.yaml is bumped + CHANGELOG has a new section
git tag -a v1.2.0 -m "…release notes, become Play 'What's new'…"
git push origin v1.2.0
```

- Tag matches `v*` → [`release.yml`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/.github/workflows/release.yml) fires.
- Non-`v` tag → workflow ignores it.
- Tags matching `v*-suffix` (e.g. `v1.3.0-beta.1`) are marked as GitHub pre-releases.

## Job graph

```
version → verify → android-release + ios-release → github-release
                         ↑                  ↑
                   Environment: release (required reviewers)
```

| Job | Does |
|---|---|
| `version` | Parses the tag + sets the build number from `github.run_number`. |
| `verify` | `flutter analyze` · `flutter test --coverage` · drift schema check. |
| `android-release` | Decodes keystore → signed AAB → `r0adkll/upload-google-play` to Play Console Internal. |
| `ios-release` | Imports distribution cert → downloads profiles → signed IPA → `xcrun altool` to TestFlight. |
| `github-release` | Attaches symbols + IPA + AAB to a GitHub Release, body = tag message. |

## The protected Environment

`release` is a GitHub Environment with required reviewers (owner only). **Every signing job waits on approval** before the decrypted secrets materialise — this is the hard stop that prevents an accidental tag push from uploading to TestFlight.

If you push the wrong tag:

1. Go to the run in Actions.
2. Click **Reject deployment** on the pending `release` approval.
3. Delete the tag only if nothing has been approved yet (tag deletion is blocked by ruleset unless you bypass).

## Secrets

10 required secrets stored as **Environment secrets** on the `release` Environment:

- **iOS (5):** `IOS_DISTRIBUTION_CERT_BASE64`, `IOS_DISTRIBUTION_CERT_PASSWORD`, `APPSTORE_ISSUER_ID`, `APPSTORE_KEY_ID`, `APPSTORE_PRIVATE_KEY`.
- **Android (5):** `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`, `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON`.
- Optional: `SENTRY_DSN` (only if the build should initialise Sentry on opt-in).

Rotate annually, immediately on disclosure, and immediately on contributor departure. Always revoke upstream **before** re-minting — see the rotation runbook in [`docs/release-process.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/release-process.md#credential-rotation).

## Release note sourcing

The annotated tag message becomes:

- **GitHub Release body** — in full.
- **Play Console "What's new"** — truncated to 450 bytes. Write the first sentence accordingly.
- **TestFlight release notes** — currently not set by the workflow.

Tip: the commit history on `main` since the last tag is the raw material; distil it down into Added / Changed / Fixed / Security / Internal buckets ([`CHANGELOG.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/CHANGELOG.md) is the canonical long-form).

## Manual steps that stay manual

- **Play production track promotion** — review + click Promote in Play Console after Internal build verification.
- **External TestFlight testers** — add to the external group in App Store Connect.
- **Bumping `pubspec.yaml`** — happens in the release-prep commit on `main`, not by the workflow.

## Post-release

Watch Sentry for the first hour. Any spike on a frame the v1.2 Sentry redaction hooks did not catch is a rollback trigger — revert the merge, redraft the release notes, bump a patch, re-tag.

> Source: [`docs/release-process.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/release-process.md) · [`.github/workflows/release.yml`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/.github/workflows/release.yml)
