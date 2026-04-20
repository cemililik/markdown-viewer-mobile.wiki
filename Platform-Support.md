# Platform Support

## Supported

| Platform | Minimum | Target |
|---|---|---|
| iOS / iPadOS | **14.0** | 17.x |
| Android | **API 26 (Android 8.0)** | **API 35** |

Phone **and** tablet form factors on both platforms.

HarmonyOS devices that support the Android runtime can install the Android APK; native HarmonyOS support is explicitly out of scope for v1 (see [`ADR-0009`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0009-platform-scope.md)).

## Out of scope (v1)

- Desktop (macOS / Windows / Linux)
- Web
- Wear OS / watchOS
- HarmonyOS native

## Device test matrix

**iOS:** iPhone SE (2nd gen), iPhone 12, iPhone 15 Pro, iPad (9th gen), iPad Pro 12.9".
**Android:** Pixel 4a, Pixel 6a, Pixel 8 Pro, Galaxy Tab A8.

## Form-factor guarantees

- Layout adapts above **320 dp** width.
- iOS Slide Over + split screen must not crash (bounds may be awkward, but no crash).
- No dedicated foldable / dual-screen UI in v1.
- Dynamic Type on iOS, system font scale on Android — honoured up to platform maximum without overflow.

## Platform-specific surface

| Feature | iOS | Android |
|---|---|---|
| File picker | `UIDocumentPickerViewController` | SAF `ACTION_OPEN_DOCUMENT` |
| Folder access | Security-scoped bookmarks (native bridge) | SAF tree URI (native bridge) |
| Share | Cupertino share sheet | `Intent.ACTION_SEND` |
| Default `.md` handler | `CFBundleDocumentTypes` | `ACTION_VIEW` intent filter + `flutter_deeplinking_enabled=false` |
| Back gesture | Standard | Predictive back on API 34+ |
| Font scaling | Dynamic Type | System font scale |

> Source: [`docs/platform-support.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/platform-support.md) · [`ADR-0009`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0009-platform-scope.md)
