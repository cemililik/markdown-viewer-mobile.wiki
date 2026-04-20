# How To: Add a UI Language

Ship a new locale to the `flutter_localizations` + `intl` ARB pipeline in under 30 minutes.

## 1. Copy the source ARB

```bash
cp lib/l10n/app_en.arb lib/l10n/app_<locale>.arb
```

Replace `<locale>` with a [BCP 47](https://tools.ietf.org/html/bcp47) tag — `de`, `fr`, `es-419`, etc.

## 2. Rewrite the metadata

Open the new file and change the top-level `@@locale`:

```json
{
  "@@locale": "de",
  "appTitle": "Markdown Viewer",
  "…": "…"
}
```

Leave every `@key` description block intact — they're copied from EN for reference but only matter in the source file.

## 3. Translate values

- Keep the same **ICU plural / select** syntax as EN (`{count, plural, =0{…} =1{…} other{…}}`).
- Keep placeholder **names** identical (`{name}`, `{count}`). The runtime feeds those by name.
- Target length budget is **1.3×** the EN string — German / Turkish can blow past column widths if you're not careful.
- Verify plurals at `0 / 1 / 2 / 11` values.

## 4. Regenerate + verify

```bash
flutter gen-l10n
flutter analyze --no-pub
flutter test test/unit/l10n/locale_completeness_test.dart
```

`locale_completeness_test` asserts every other locale mirrors the EN **key set and `@key` metadata count**. A missing key or a missing `@key` block fails the test — the same check runs in the pre-commit hook.

## 5. Expose in Settings

Edit [`l10n.yaml`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/l10n.yaml) and add the new locale to `preferred-supported-locales`:

```yaml
preferred-supported-locales:
  - en
  - tr
  - de  # new
```

Without this step the locale will still be **auto-matched** from the device locale, but won't be selectable from the **Settings → Language** segmented button.

## 6. Smoke-test on device

- Flip the system language to the new locale, relaunch — UI should render end-to-end.
- Check onboarding, Settings, library empty states, error snackbars.
- Watch for overflow at the system maximum font scale.

## Rules of thumb

- `app_en.arb` is the **single source of truth**. Adding a string to another locale without adding it to EN is a pre-commit failure.
- Widgets pull translations via `context.l10n.<key>` from [`lib/core/l10n/build_context_l10n.dart`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/lib/core/l10n/build_context_l10n.dart).
- `AppLocalizations.localizationsDelegates` and `supportedLocales` must be registered on `MaterialApp` — already done in [`lib/app/app.dart`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/lib/app/app.dart).

> Source: [`docs/how-to/add-a-language.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/how-to/add-a-language.md) · [`docs/standards/localization-standards.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/standards/localization-standards.md)
