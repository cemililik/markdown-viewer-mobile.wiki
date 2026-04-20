# Vision

## The problem

Reading Markdown on a phone is fragmented. Editors render it poorly or not at all, web viewers need the internet, cloud apps lock documents behind accounts, and nothing renders Mermaid + LaTeX + admonitions + syntax-highlighted code faithfully in a single reading-first interface.

## The mission

Be the best **mobile reading experience** for `.md` documents.

- **Complete rendering** — every block type a contributor uses on GitHub / Obsidian / their team wiki.
- **Offline-first** — after an optional one-time sync, zero network required.
- **Privacy-respecting** — no accounts, no telemetry, no background traffic. PATs live only on the device.
- **Fast** — < 500 ms to open a 1 MB doc, < 1 s to paint a typical Mermaid diagram, 60 fps on 10 000-line docs.

## Who it is for

- Developers reading their own `.md` files, GitHub issues, and team docs on the go.
- Technical writers and students who work in Obsidian / Logseq / vanilla Markdown.
- Anyone who wants a phone reader that's read-only by design, not by accident.

## Explicit non-goals for v1

| Not v1 | Why |
|---|---|
| Editing or notes | Dedicated editors already win at this; we stay in the reading lane. |
| Cloud accounts / collaboration | Would break the offline-first + zero-telemetry promise. |
| Desktop / Web build | Phone is the underserved surface; desktop tools abound. |
| Non-GitHub sync providers | Out of scope for v1; tracked as a post-v1 candidate ([[Roadmap]]). |
| HarmonyOS native | Out of scope — see [`ADR-0009`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0009-platform-scope.md). Android build still installs on HarmonyOS. |
| Telemetry / analytics | Crash reports only, consent-gated — see [`ADR-0014`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/decisions/0014-logging-and-observability.md). |

## Success metrics

- 1 MB markdown opens in under **500 ms** end-to-end on a Pixel 6a.
- A typical Mermaid diagram paints in under **1 s**.
- 60 fps while scrolling a 10 000-line document.
- Install size under **20 MB**.
- Crash rate near **zero** per 1 000 sessions.

> Source: [`docs/vision.md`](https://github.com/cemililik/markdown-viewer-mobile/blob/main/docs/vision.md)
