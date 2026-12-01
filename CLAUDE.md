# ClaudeProject

## Overview
A simple calculator web app. Everything (HTML, CSS, JS) lives in `index.html`,
with no dependencies or build step.

- Supports + − × ÷, %, ±, √ (square root), decimals, chained operations (evaluated left to right).
- Keyboard: digits, + - * /, Enter or = (equals), Backspace, Esc (clear).
- Results are rounded to 12 significant digits to hide float noise (0.1 + 0.2 = 0.3).
- Division by zero shows "Error".

## Environment
- OS: Windows 10, PowerShell as the default shell
- Version control: git, default branch `main`

## Commands
- Run: open `index.html` in a browser (`Start-Process index.html`). No install or build.

## Conventions
- Keep changes small and focused; explain non-obvious decisions in comments.
- Don't commit secrets (.env files, API keys, credentials).
- Ask before committing or pushing.
