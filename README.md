# Claude Usage

> **Disclaimer:** This plugin is an independent community project and is not affiliated with, endorsed by or supported by Anthropic. It uses an undocumented endpoint of the Claude OAuth API that may change or stop working at any time without notice.

Obsidian plugin that shows your Claude plan and subscription usage in the status bar, with optional support for Gemini / Antigravity usage via the local `agy` CLI. Which Claude windows appear depends on your plan: the 5-hour window, the weekly window and model-specific weekly windows are shown only if the API reports them for your account (Ultra, for example, has no 5-hour window).

The plugin reads the OAuth token from the Claude Code credentials file (or the login keychain on macOS) and uses it to query the usage endpoint and, every 6 hours, the profile endpoint for the plan name. It never writes the token and never refreshes it itself.

When Gemini support is enabled in settings, the plugin shows both clients side by side separated by `|` (`Claude … | Gemini …`), each with its own tooltip, click refresh and backoff. It runs `agy usage --json` asynchronously, converts the reported remaining fractions into used percentages (matching the Claude rings and thresholds), and displays the Gemini 5-hour and weekly windows. Third-party model pools reported by Antigravity (e.g. "Claude and GPT models") are shown in the tooltip and click notice rather than the status bar.

## Display

The plan name (e.g. `Pro`, `Max`, `Ultra`) comes first, read from your Claude profile and refreshed every 6 hours. Then one 14px ring per active window, followed by the percentage and the time left until reset (`47m`, `4h52m`, `4d7h`).

- Below the warning threshold: neutral ring
- At or above the warning threshold (default 75 %): ring in `--text-warning`
- At or above the critical threshold (default 90 %): ring in `--text-error` plus a ⚠ glyph, so the state does not depend on colour alone

Model-specific weekly windows that the API marks as not active are left out of the status bar.

Hovering the status bar item shows the plan and all windows, including inactive ones, with their reset time and the timestamp of the last fetch. Clicking it shows the same values as a notice.

## Requirements

- Obsidian 1.13.0 or newer, desktop only
- Claude Code installed and signed in via `/login`. The token needs the `user:profile` scope. A token from `claude setup-token` is not sufficient.
- Linux and Windows: credentials file at `~/.claude/.credentials.json` (path configurable in settings)
- macOS: Claude Code stores the credentials in the login keychain (service `Claude Code-credentials`). The plugin reads them via `/usr/bin/security`; the file is only a fallback. If macOS asks for keychain access, choose "Always Allow".
- Optional Gemini support: Antigravity CLI (`agy`) installed and signed in (`agy login`). Disabled by default.

## Installation

Manual:

1. Copy `main.js`, `manifest.json` and `styles.css` to `<Vault>/.obsidian/plugins/claude-usage/`
2. Reload Obsidian and enable the plugin under *Community plugins*

Via BRAT: add `eightk1ll/obsidian-claude-usage` as a beta plugin.

## Settings

| Option | Default | Meaning |
|---|---|---|
| Credentials path | `~/.claude/.credentials.json` | File the token is read from (Linux, Windows; fallback on macOS) |
| Poll interval | 15 minutes | Time between two API requests |
| Warning threshold | 75 % | Ring switches to warning colour |
| Critical threshold | 90 % | Ring switches to error colour plus glyph |
| Show plan | on | Plan name in front of the rings |
| Show time until reset | on | Countdown next to the percentage |
| Show Gemini usage | off | Shows Gemini / Antigravity usage next to Claude (separated by `\|`) via `agy usage --json` |
| Antigravity CLI path (`agy`) | auto | Optional override for the `agy` binary path (auto-detects `~/.local/bin/agy`, `/usr/local/bin/agy`, `/opt/homebrew/bin/agy`, or `PATH`) |

The command `Refresh usage now` in the command palette triggers a manual fetch.

## Error handling and backoff

Errors that do not resolve on their own (expired token, 401, 403, 429, network errors) put the plugin on hold. The hold grows with each consecutive failure: 15, 30, 60, 120, 240 minutes. A `Retry-After` header from the server extends the hold but never shortens it. The hold also applies to manual refreshes.

The backoff state is persisted in `data.json`, so restarting Obsidian does not reset it. Without this, a permanent error would produce hundreds of requests overnight and trigger a 429 on its own.

An expired token is detected before the request is sent and shown as a hint. The fix in all cases: run `claude` and execute `/login`.

## Why these permissions

Obsidian's automated review flags three behaviours. All of them are needed for the plugin to work:

- **Filesystem access (`fs`)**: reads `~/.claude/.credentials.json` on Linux and Windows. Nothing is written.
- **Shell execution (`child_process`)**: on macOS, runs `/usr/bin/security find-generic-password -s "Claude Code-credentials" -w` to read the token from the login keychain. When optional Gemini support is enabled, runs `agy usage --json` asynchronously to read local Antigravity quota data. No other commands are executed.
- **Network**: one request to `api.anthropic.com/api/oauth/usage` per poll interval.

## Privacy

- The token is read from the local credentials file or the macOS login keychain only. It is sent exclusively to `api.anthropic.com` as a bearer header.
- No telemetry, no third-party services, no data stored outside `data.json` in the plugin folder.
- Network access is limited to the two endpoints listed below.

## Technical notes

- The usage endpoint is not part of Anthropic's public API. Expect breakage after upstream changes; the plugin fails closed (shows `Claude ?`, backs off) instead of retrying aggressively.
- Endpoints: `https://api.anthropic.com/api/oauth/usage` and `https://api.anthropic.com/api/oauth/profile`, both with header `anthropic-beta: oauth-2025-04-20`. From the profile response only `organization.plan_display_label` is used; nothing is stored.
- Requests go through `requestUrl` from the Obsidian API
- No build step: `main.js` runs as is, no dependencies beyond the Obsidian API

## License

MIT
