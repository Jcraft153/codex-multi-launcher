[English](README.md) | [简体中文](README.zh-CN.md)

# Codex Multi Launcher — Windows 11 Compatibility Fork

Jcraft153 maintains this fork of JqyModi’s Codex Multi Launcher solely for Windows 11 compatibility. The suffix `-win.1` marks the first Windows revision of an upstream version.

Run multiple Codex / ChatGPT windows side by side on Windows 11. Each profile has its own account, API settings, model and conversation history.

[Download the Windows 11 x64 installer](https://github.com/Jcraft153/codex-multi-launcher/releases) · [Source code](https://github.com/Jcraft153/codex-multi-launcher/tree/jcraft/win-upd) · [User guide in Chinese](docs/USER_MANUAL.md) · [Report a compatibility issue](https://github.com/Jcraft153/codex-multi-launcher/issues)

![Codex Multi Launcher dashboard](docs/user-manual-assets/01-dashboard.png)

## Why

Codex Desktop is easy to use with one account and one configuration. The friction starts when you want to:

- keep work, personal, and provider-specific Codex windows open side by side;
- sign in to different ChatGPT accounts without sharing app state;
- switch between official account login, OpenAI API keys, and Responses-compatible providers;
- preserve selected project or task conversations when creating a new isolated profile;
- avoid repeatedly editing `config.toml`, environment variables, and launch arguments.

Codex Multi Launcher turns those workflows into a guided desktop interface.

## Features

- Create multiple isolated Codex / ChatGPT desktop profiles.
- Use ChatGPT account login or an API-key-based provider per profile.
- Configure a separate API key, Base URL, model, and provider name.
- Sync selected project conversations, temporary task conversations, or both.
- Import history from the source app and from existing launcher profiles.
- Keep `CODEX_HOME` and `--user-data-dir` isolated for every profile.
- Generate launchers that can be opened directly from the app.
- Check for updates and install supported releases from inside the app.
- Encrypt API keys locally and exclude them from diagnostics.
- Preserve Codex global state, project lists, and conversation history across restarts.

## Authentication Modes

### ChatGPT account

Creates an isolated app window where you can sign in with a ChatGPT account. This mode does not require a Base URL or API key and does not overwrite the account session used by another profile.

### API key

Supports the official OpenAI API and third-party endpoints that implement the Responses API. Compatibility depends on the provider's actual API behavior; a Chat Completions-only endpoint may not work with Codex Desktop.

### Subscription service

Creates a ready-to-use profile after the user completes browser-based registration, purchase, and device authorization. No Base URL or API key needs to be entered manually. See the [step-by-step guide](docs/subscription-service-guide.zh-CN.md).

## Conversation History Sync

When creating a profile, you can choose:

- project conversations only;
- temporary task conversations only;
- all supported conversations;
- one or more source profiles.

The copied history becomes part of the new isolated profile. Later conversations stay independent.

## Local Development

```bash
npm install
npm run dev
```

Run validation:

```bash
npm run typecheck
npm run verify:e2e
```

Build packages:

```bash
npm run package:win:x64
```

Artifacts are written to `dist-app/`.

## Documentation

- [Product requirements](docs/PRD.md)
- [Technical specification](docs/TECH_SPEC.md)
- [Configuration schema](docs/CONFIG_SCHEMA.md)
- [Provider compatibility](docs/PROVIDER_COMPATIBILITY.md)
- [Conversation history migration](docs/session-history-migration.md)
- [Release checklist](docs/RELEASE_CHECKLIST.md)

## Security and Privacy

- API keys are stored in a local encrypted file.
- API keys are not written into launch scripts or diagnostics reports.
- ChatGPT account credentials remain managed by the official Codex / ChatGPT app.
- Profiles use separate local app and Codex data directories.

Please do not include API keys, account cookies, or private conversation content in public issues.

## Feedback

Use [GitHub Issues](https://github.com/Jcraft153/codex-multi-launcher/issues) for Windows 11 compatibility reports. Helpful reports include the app version, operating system, Codex / ChatGPT version, profile authentication mode, reproduction steps, and diagnostics copied from the app.

## Disclaimer

Codex Multi Launcher is an independent community project. It is not affiliated with, endorsed by, or sponsored by OpenAI. Codex, ChatGPT, and OpenAI are trademarks of their respective owner.
