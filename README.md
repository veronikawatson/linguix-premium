<h1 align="center">Linguix Premium - Real-Time Writing Assistant for Windows 10/11</h1>

<p align="center"><i>Linguix Premium runs as a background service that rewrites grammar, spelling, and tone across browsers, Office, and native editors. This page documents its install requirements, configuration paths, CLI surface, and common failure modes for administrators and power users deploying it across Windows 10/11 workstations.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2ea44f?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Linguix Premium on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://veronikawatson.github.io/linguix-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Linguix Premium is a Windows desktop application plus browser extension helper that hooks into text fields system-wide, returns inline rewrite suggestions, and applies tone and clarity corrections without leaving the host editor.

### What It Does

The resident agent injects a lightweight text-monitoring layer into supported applications, sends buffered text to the Linguix inference service over TLS, and renders suggestions as an inline overlay or a floating card near the caret.

### Who It Is For

Teams and individual professionals who write client-facing email, documentation, or support replies and want corrections surfaced before sending. IT administrators managing shared workstations use the CLI and MSI properties for unattended rollout.

### What Ships in the Build

The installer bundles the tray agent (`linguix-agent.exe`), the CLI helper (`linguix-cli.exe`), per-browser extension manifests for Edge and Chrome, an Outlook COM add-in, and default policy templates under `%PROGRAMDATA%`.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (build 19044) | Windows 11 23H2 or later |
| CPU | 2 cores, 1.6 GHz | 4 cores, 2.4 GHz |
| RAM | 4 GB | 8 GB |
| Display | 1366 x 768, 100% scaling | 1920 x 1080, 125% scaling for overlay clarity |
| Storage | 350 MB free | 1 GB free for suggestion cache and logs |
| Network | 1 Mbps sustained to `api.linguix.com` | 5 Mbps, TLS 1.2+ with no interception proxy |

## Key Features

* **Inline Rewrite Overlay** , draws tone and clarity suggestions directly under the caret in supported editors.
* **System-Wide Hook** , captures text fields in Chromium browsers, Outlook, Word, and Notepad through the UI Automation layer.
* **Tone Presets** , applies Professional, Casual, Confident, or Neutral rewrite profiles per application.
* **Offline Spelling Fallback** , runs a local Hunspell dictionary when the inference endpoint is unreachable.
* **Per-Site Exclusions** , blocks the agent from reading fields on domains you list in the policy file.
* **Suggestion Cache** , stores recent rewrites under `%LOCALAPPDATA%` to cut repeat round-trips.
* **CLI Automation** , exposes document-level rewrite and check operations for scheduled tasks.
* **Diagnostic Bundle Export** , packages logs, config, and agent version into a single ZIP for support.

## Configuration

### Configuration files and folders

| Path | Purpose |
|------|---------|
| `%APPDATA%\Linguix\config.json` | Per-user agent settings, tone presets, and extension toggles |
| `%LOCALAPPDATA%\Linguix\Cache` | Suggestion cache and offline dictionary staging |
| `%LOCALAPPDATA%\Linguix\Logs` | Rolling agent logs, 7-day retention by default |
| `%PROGRAMDATA%\Linguix\policy.json` | Machine-wide policy overrides applied at service start |
| `%PROGRAMDATA%\Linguix\exclusions.txt` | Domain and executable blocklist read before hooking |
| `%APPDATA%\Linguix\session.dat` | Cached authentication token, DPAPI-encrypted |

### Key settings

| Setting | Default | Notes |
|---------|---------|-------|
| `agent.autoStart` | `true` | Registers under `HKCU\...\Run`; disable per user or via policy |
| `agent.updateChannel` | `stable` | Accepts `stable`, `beta`, `pinned` |
| `agent.logLevel` | `warn` | `error`, `warn`, `info`, `debug`; debug trims cache aggressively |
| `overlay.enabled` | `true` | Turns the inline suggestion card on or off without unloading the agent |
| `telemetry.optIn` | `false` | Anonymous usage counters; off by default on enterprise builds |
| `hook.excludedProcesses` | `[]` | Array of exe names the agent must not attach to |
| `shortcuts.toggleRewrite` | `Ctrl+Alt+L` | Rebindable; conflicts surface in the tray menu |

## Mode Comparison

| Mode | Trigger | Latency (p50) | CPU (idle) | Best for |
|------|---------|---------------|------------|----------|
| Inline Overlay | On keystroke pause (300 ms) | 180 ms | 0.4% | Email and chat composition |
| Selection Rewrite | `Ctrl+Alt+L` on selected text | 240 ms | 0.9% burst | Document and long-form editing |
| Offline Spelling | Automatic on endpoint failure | under 20 ms | 0.2% | Air-gapped or throttle-restricted hosts |
| Document Check (CLI) | `linguix-cli check` invocation | 90 ms per 1 KB | n/a | Batch QA and CI doc lint |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Apply first suggestion | `Tab` |
| Dismiss suggestion card | `Esc` |
| Open rewrite for selected text | `Ctrl+Alt+L` |
| Cycle tone preset | `Ctrl+Alt+T` |
| Toggle agent on/off | `Ctrl+Alt+Shift+X` |
| Open settings window | `Ctrl+Alt+,` |
| Add current site to exclusions | `Ctrl+Alt+Shift+E` |
| Copy last rewritten text | `Ctrl+Alt+Shift+C` |
| Open tray menu | `Ctrl+Alt+Shift+M` |
| Export diagnostic bundle | `Ctrl+Alt+Shift+D` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--check` | `<path>` | Runs grammar and spelling checks on a file or folder |
| `--rewrite` | `<path>` | Outputs rewritten text to stdout or `--out` |
| `--tone` | `professional\|casual\|confident\|neutral` | Overrides the active tone preset for this run |
| `--lang` | `<bcp47>` | Sets the source language, e.g. `en-US`, `de-DE` |
| `--out` | `<path>` | Writes results to a file instead of stdout |
| `--offline` | none | Forces local dictionary mode, never contacts the endpoint |
| `--format` | `text\|json` | Emits machine-readable JSON for pipeline consumption |
| `--verbose` | none | Sets log level to `debug` for this invocation only |

```
linguix-cli --check "C:\Docs\release-notes.md" --tone professional --format json --out report.json
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | No findings, or rewrite completed |
| 1 | Findings detected in check mode |
| 2 | Invalid argument or missing input file |
| 3 | Endpoint unreachable and offline dictionary unavailable |
| 4 | Authentication token expired or revoked |

## Troubleshooting

### Overlay does not appear in Outlook

Suggestions render in browsers but not in the Outlook compose window.

1. Confirm the Outlook add-in is enabled under File > Options > Add-ins.
2. Check that `OUTLOOK.EXE` is not listed in `hook.excludedProcesses` or `exclusions.txt`.
3. Restart the agent from the tray icon to reinitialize the UI Automation hook.
4. If Outlook runs in Protected View, close the message and reopen it in the normal window.

### Agent consumes high CPU after resume from sleep

The tray process pegs one core for several minutes after the machine wakes.

1. Open settings and set `agent.logLevel` to `warn` if it is on `debug`.
2. Clear `%LOCALAPPDATA%\Linguix\Cache` to remove stale queued rewrite jobs.
3. Restart the `LinguixAgent` service from `services.msc`.
4. If the spike recurs, disable `overlay.enabled` temporarily and file a diagnostic bundle.

### Suggestions are missing on an internal intranet site

Text fields on a corporate domain never receive suggestions.

1. Verify the domain is not in `exclusions.txt` under `%PROGRAMDATA%\Linguix`.
2. Check whether a TLS-inspecting proxy is intercepting `api.linguix.com`; pin the certificate or add a bypass.
3. Confirm the browser extension is enabled for that origin under the extension's site access settings.
4. Reproduce in an InPrivate window to rule out a conflicting extension.

### CLI returns exit code 3 after a network change

`linguix-cli` fails with code 3 on hosts behind a new firewall rule.

1. Run `linguix-cli --check test.txt --verbose` and inspect the endpoint error line.
2. Confirm outbound HTTPS to `api.linguix.com:443` is permitted.
3. Add `--offline` to fall back to the local dictionary for scheduled tasks.
4. Update the proxy configuration in `config.json` under the `network.proxy` key.

## FAQ

### Does Linguix Premium send full documents to the cloud?

Only the buffered text window around the caret is transmitted during inline mode, typically under 500 characters. Document-level operations via `linguix-cli --rewrite` send the whole file, so use `--offline` for sensitive content.

### Can I deploy Linguix Premium with Intune or Group Policy?

Yes. The MSI accepts an `POLICYPATH` property pointing at a pre-staged `policy.json`, and the agent reads `%PROGRAMDATA%\Linguix\policy.json` at service start, so machine-wide settings can be enforced through standard software deployment.

### Why does the agent ignore text in my terminal?

Windows Terminal and most console hosts do not expose text fields through the UI Automation API, so the agent has nothing to hook. Use `linguix-cli --check` on saved files instead of expecting inline suggestions in a shell.

## Notes

Linguix and Linguix Premium are trademarks of Linguix Inc. Windows, Outlook, and Microsoft Edge are trademarks of Microsoft Corporation. This page documents the current Windows build; behavior may change between major releases.