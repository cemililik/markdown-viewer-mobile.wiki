# Contributing

## Workflow

```mermaid
sequenceDiagram
    participant You
    participant Fork
    participant PR
    participant Main
    You->>Fork: git checkout -b feature/...
    You->>Fork: commits
    You->>Fork: git push
    You->>PR: gh pr create --base main
    Note over PR: CI runs<br/>Lint · Android · iOS
    PR->>Main: Merge (owner only)
```

- **Direct pushes to `main` are blocked** by branch protection. Every change goes through a PR.
- **Required status checks:** `Lint, analyze, test`, `Android debug build`, `iOS debug build`. All three must be green.
- **Required:** force-push and branch deletion on `main` are disabled. Conversation resolution required before merge.
- Admin bypass exists for emergency surgery — don't use it.

## Branch + commit shape

- Branches: `feat/...`, `fix/...`, `chore/...`, `docs/...`, `refactor/...`, `release/...`.
- One thematic batch per commit, Conventional Commits-style subject line. Body explains **why**, not **what**.
- Trailer `Co-Authored-By:` when pair-programming / agent-assisted.
- Don't skip hooks (`--no-verify`). If a hook fails, investigate root cause.
- Drift / Freezed / Riverpod generated files **are** committed — run `dart run build_runner build --delete-conflicting-outputs` after every schema edit or the `git diff --exit-code -- '*.g.dart'` CI gate will fail.

## What to read before coding

1. [[Architecture]] — layers + feature module map
2. [[Standards]] — the review bar
3. [[ADR-Index]] — know-before-you-disagree
4. [[Rendering-Pipeline]] — if you're touching the viewer

## Opening a PR

Use the `gh` CLI:

```bash
gh pr create --base main --title "feat(library): …" --body "$(cat <<'EOF'
## Summary
- <bullets>

## Test plan
- [ ] …

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

PR title ≤ 70 chars, description carries the detail. **Both** a summary and a test-plan checklist are required.

## Issues

Three templates ([/issues/new/choose](https://github.com/cemililik/markdown-viewer-mobile/issues/new/choose)):

- 🐛 **Bug Report** — app version, platform, OS version, feature area, repro markdown snippet, screenshots / logs.
- ✨ **Feature Request** — problem + proposal + alternatives; filter against [[Roadmap]] and post-v1 candidates first.
- 📚 **Documentation** — wrong / missing / confusing content in the repo docs or wiki.

Questions go to [Discussions](https://github.com/cemililik/markdown-viewer-mobile/discussions); security reports go privately through [Security Advisories](https://github.com/cemililik/markdown-viewer-mobile/security/advisories) — never a public issue.

## Coverage floor

- Line coverage ≥ **80 %** overall.
- Domain ≥ **95 %**.
- Every new feature ships with unit + widget tests; refactors keep existing tests green.

See [[Standards]] for the full testing / security / a11y / perf / l10n bar.
