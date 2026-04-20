# Rendering Pipeline

From `.md` on disk to pixels on screen, in five stages. Full budgets + worked example in [`docs/rendering-pipeline.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/rendering-pipeline.md).

## Stages

```mermaid
flowchart LR
    A[Decode<br/>UTF-8 + BOM] --> B[Parse<br/>markdown AST]
    B --> C[Transform<br/>TOC + anchor index]
    C --> D[Build<br/>markdown_widget]
    D --> E[Paint<br/>InteractiveViewer / WebView]
```

| Stage | Does | Notes |
|---|---|---|
| **Decode** | UTF-8 + BOM-safe decode | Docs > 200 KB route the rest through `compute()`. |
| **Parse** | `package:markdown` with GFM + footnotes + custom `MermaidBlockSyntax`, `MathBlockSyntax`, `MathInlineSyntax`. | Inline + display math capped at 8 000 code units per body (DoS guard). |
| **Transform** | Resolve relative paths, build TOC stamped with top-level block indices for `Scrollable.ensureVisible`, strip footnote definitions, normalise code-block languages. | |
| **Build** | `markdown_widget` wraps the AST in Flutter widgets. | TOC + in-doc search hook here. |
| **Paint** | Standard Flutter paint for text; mermaid + diagrams have their own paths. | See below. |

## Mermaid sub-pipeline

1. Pre-warmed `HeadlessInAppWebView` loaded from a sandboxed `data:` URI with the bundled `mermaid.min.js`.
2. `window.renderMermaid(id, code, themeCss)` hooks into the sandbox; the CSS blob is written to a stable `<style id="__mermaid_theme__">` node before each paint (mermaid v11 silently drops `themeCSS` from `%%{init}%%` pragmas, so this overlay is how dark-mode theming lands).
3. After two `requestAnimationFrame` ticks the JS side measures the SVG's bounding rect and posts `{ state: 'ready', width, height }`.
4. Dart calls `controller.takeScreenshot(rect: …)` — the native WKWebView snapshot API sidesteps canvas-taint limits.
5. Bytes cached in an LRU keyed on `sha256(themedSource + '\u0000' + themeCss)` so light / dark variants coexist without stomping.

## Code highlight sub-pipeline

- `re_highlight` tokenises source; `flutter_highlighting` maps tokens to `ColorScheme`-derived spans.
- 150+ language grammars bundled; `_extensionFor` falls back to the plain-text grammar when the fence hint is unknown.

## Math sub-pipeline

- `flutter_math_fork` renders inline + display math.
- Pipe-table cells containing `$…$` are wrapped in an `_IntrinsicSafe` `RenderProxyBox` because `flutter_math_fork` deliberately throws on intrinsic-width queries; `SelectionContainer.disabled` prevents `SelectionArea` from walking into the math render tree.

## Performance budgets

| Metric | Target |
|---|---|
| Decode + parse 1 MB | < 200 ms (Pixel 6a) |
| Widget build 1 MB | < 150 ms |
| Mermaid typical | < 800 ms (iPhone 12) |
| Code highlight 1 000 lines | < 50 ms |

> Source: [`docs/rendering-pipeline.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/rendering-pipeline.md) · [`docs/decisions/0005-mermaid-rendering.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0005-mermaid-rendering.md)
