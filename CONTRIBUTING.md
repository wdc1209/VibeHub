# Contributing to Vibe Hub

Thank you for helping improve Vibe Hub on macOS.

## Scope & Architecture Principles

1. **Local-first privacy**: Never commit `.env`, `.vibe-hub/`, API keys, voice recordings, or personal runtime logs. Review [SECURITY.md](./SECURITY.md) and [PRIVACY.md](./PRIVACY.md) before opening a pull request.
2. **Native macOS shell + modular routing**: Keep `vibe-hub-mac/` native SwiftUI/AppKit interactions responsive while keeping target dispatchers modular under `bridge/`.
3. **Preserve manual edits**: Any prompt rewrite or compression improvement must preserve user manual edits across iterations.

## Development & Verification

1. Fork the repository and create a descriptive branch (`fix/...`, `feat/...`, or `docs/...`).
2. Run the local smoke check before submitting changes:
   ```bash
   ./smoke-test.sh
   ```
3. Verify no local absolute paths or credentials appear in tracked files:
   ```bash
   git diff --check
   ```
4. Open a Pull Request describing the target tools tested (e.g., Claude Code, OpenAI Codex, Cline, VS Code) and macOS version.
