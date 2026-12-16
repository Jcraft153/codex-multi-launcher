[English](README.md) | [简体中文](README.zh-CN.md)

# Codex Multi Launcher — Windows 11 Compatibility Fork

Jcraft153 maintains this fork of JqyModi’s Codex Multi Launcher solely for Windows 11 compatibility. 
The suffix `-win.x` marks the Windows revision of an upstream version.
I may release major updates if the original repo is not updated - this was only to temporarily create some fixes so I could use Modi's work :)

Run multiple Codex / ChatGPT windows side by side on Windows 11. Each profile has its own account, API settings, model and conversation history.

[Download the Windows 11 x64 installer](https://github.com/Jcraft153/codex-multi-launcher/releases) · [Source code](https://github.com/Jcraft153/codex-multi-launcher/tree/jcraft/win-upd) · [Windows 11 user manual (English)](WINDOWS_GUIDE.md) · [中文用户手册](https://jqymodi.github.io/codex-multi-launcher/manual.html) · [Report a compatibility issue](https://github.com/Jcraft153/codex-multi-launcher/issues)

![Codex Multi Launcher dashboard](user-manual-assets/01-dashboard.png)

## What It Solves

- Run work, personal, and provider-specific Codex windows side by side.
- Sign in to different ChatGPT accounts with isolated app state.
- Switch between account login, OpenAI API keys, and Responses-compatible providers.
- Copy selected project or temporary-task conversations into a new profile.
- Avoid manual `config.toml`, environment variable, and launch-argument changes.

## Current Features

- Isolated `CODEX_HOME` and `--user-data-dir` for every profile.
- ChatGPT account login and API-key authentication modes.
- Guided subscription setup without manually entering a Base URL, model, or API key.
- Separate API key, Base URL, model, and provider settings.
- Conversation history sync from the source app or existing profiles.
- Project-only, temporary-task-only, or full supported history scope.
- In-app update checks and installation.
- Local encrypted API-key storage and redacted diagnostics.
## Feedback

Open a [GitHub Issue](https://github.com/Jcraft153/codex-multi-launcher/issues) with the app version, operating system, Codex / ChatGPT version, authentication mode, reproduction steps, and diagnostics copied from the app.

Do not include API keys, account cookies, or private conversation content.

## Community

Thanks to the [Linux.do](https://linux.do/) community for early feedback, testing, and ongoing discussion.

## Disclaimer

Codex Multi Launcher is an independent community project. It is not affiliated with, endorsed by, or sponsored by OpenAI.
