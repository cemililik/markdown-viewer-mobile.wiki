# Quick Start

## Prerequisites

- **Flutter** `≥ 3.41` (the `flutter-action` CI pins `3.41.4`).
- **Dart** `3.7.x`+ (ships with Flutter).
- **Xcode** 26.x for iOS builds (ITMS-90725 requirement).
- **Android Studio** / command-line SDK with **API 35** target and **API 26** min.

## Clone, build, run

```bash
git clone https://github.com/cemililik/markdown-viewer-mobile.git
cd markdown-viewer-mobile

flutter pub get
flutter gen-l10n
dart run build_runner build --delete-conflicting-outputs

bash tool/fetch_mermaid.sh    # downloads the pinned mermaid.min.js (not committed)
bash tool/install-hooks.sh    # installs the mandatory pre-commit hook

flutter test
flutter run                    # pick a connected device / simulator
```

## What the setup steps do

| Step | Purpose |
|---|---|
| `flutter pub get` | Resolves every caret-pinned dependency listed in `pubspec.yaml`. |
| `flutter gen-l10n` | Regenerates `lib/l10n/generated/` from `app_en.arb` + `app_tr.arb`. |
| `dart run build_runner build` | Drift schema + Riverpod codegen + Freezed + go_router. |
| `tool/fetch_mermaid.sh` | Pulls the bundled `mermaid.min.js` — checksummed, never committed to keep the repo size sane. |
| `tool/install-hooks.sh` | Wires `core.hooksPath` to the repo's pre-commit hook (format + analyze + ARB parity). |
| `flutter test` | Runs the full suite including the golden-image + drift migration tests. |

## Common tasks

- **Regenerate after editing `*.g.dart` sources** —
  `dart run build_runner build --delete-conflicting-outputs`
- **Regenerate after ARB edits** —
  `flutter gen-l10n`
- **Run a single test file** —
  `flutter test test/unit/features/viewer/…`
- **Analyze without pub fetch** —
  `flutter analyze --no-pub`
- **Format the project** —
  `dart format .`

## Troubleshooting

- **`mermaid.min.js` not found** — you skipped `tool/fetch_mermaid.sh`; running the app renders diagrams as an inline placeholder until it does.
- **Drift build failures after schema edit** — bump `schemaVersion` and add an `onUpgrade` handler in `app_database.dart`. See [[ADR-Index]] and the migration in the v1.2.0 batch for a worked example.
- **iOS codesign fail locally** — personal dev signing works if you flip `CODE_SIGN_STYLE = Automatic`; see [`ios/Runner.xcodeproj/project.pbxproj`](https://github.com/cemililik/markdown-viewer-mobile/tree/main/ios/Runner.xcodeproj).
- **Android build complains about network policy** — verify `android/app/src/main/res/xml/network_security_config.xml` is intact; cleartext is globally denied by design.

See [[Contributing]] for the PR workflow and [[Standards]] for the review bar.
