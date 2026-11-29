<p align="center">
  <img src=".github/assets/logo.png" width="104" height="104" alt="api.live logo">
</p>

<h1 align="center">api.live</h1>

<p align="center">
  <b>The local-first API workbench — a built-in API simulator and a Rust load engine.</b><br>
  No account. No cloud. Zero telemetry. Your requests are plain YAML in your repo.
</p>

<p align="center">
  <a href="https://github.com/apilivehq/apilive/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/apilivehq/apilive?sort=semver&color=7060ff&label=release"></a>
  <a href="https://github.com/apilivehq/apilive/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/apilivehq/apilive/total?color=b44cff&label=downloads"></a>
  <a href="LICENSE.md"><img alt="License" src="https://img.shields.io/badge/license-Free%20to%20use-ff5ca4"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-444">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-61%20tools-34d399">
</p>

<p align="center">
  <a href="https://github.com/apilivehq/apilive/releases/latest/download/api.live_0.1.0_universal.dmg"><b>⬇&nbsp; Download for macOS</b></a>
  &nbsp;·&nbsp;
  <a href="#install"><b>Install</b></a>
  &nbsp;·&nbsp;
  <a href="#use-it-as-an-mcp-server"><b>Use as MCP server</b></a>
  &nbsp;·&nbsp;
  <a href="https://api.live"><b>Website</b></a>
</p>

---

This repository hosts the **downloads, release notes and issue tracker** for api.live. It contains no
source code. api.live is free to use (see [LICENSE.md](LICENSE.md)).

## Install

### The `api` CLI (one binary — includes the MCP server)

```bash
# npm (any OS with Node)
npm i -g @apilivehq/cli

# Homebrew (macOS / Linux)
brew install apilivehq/tap/api-live-cli
```

Then `api --version`. Or grab a binary from the release tables below.

### The desktop app

```bash
# Homebrew cask (macOS)
brew install --cask apilivehq/tap/api-live
```

Or download the macOS `.dmg` below.

## Download

Everything below comes from the **[latest release](https://github.com/apilivehq/apilive/releases/latest)**.
The macOS app is signed with an Apple Developer ID and notarized by Apple — it opens with a normal
double-click, no warning.

### 🖥️ Desktop app

| Platform | Download |
|---|---|
| **macOS** · Apple silicon + Intel (universal) | [**⬇ `.dmg`**](https://github.com/apilivehq/apilive/releases/latest/download/api.live_0.1.0_universal.dmg) |

Windows and Linux desktop builds are not in this release yet — use the `api` CLI (below) on those
platforms for now.

### ⌨️ CLI (one `api` binary — includes the MCP server)

| Platform | Download |
|---|---|
| macOS · Apple silicon | [**⬇ `api-darwin-arm64.tar.gz`**](https://github.com/apilivehq/apilive/releases/latest/download/api-darwin-arm64.tar.gz) |
| macOS · Intel | [**⬇ `api-darwin-x64.tar.gz`**](https://github.com/apilivehq/apilive/releases/latest/download/api-darwin-x64.tar.gz) |
| Windows · x64 | [**⬇ `api-windows-x64.zip`**](https://github.com/apilivehq/apilive/releases/latest/download/api-windows-x64.zip) |
| Linux · x64 | [**⬇ `api-linux-x64.tar.gz`**](https://github.com/apilivehq/apilive/releases/latest/download/api-linux-x64.tar.gz) |
| Linux · arm64 | [**⬇ `api-linux-arm64.tar.gz`**](https://github.com/apilivehq/apilive/releases/latest/download/api-linux-arm64.tar.gz) |

### 📦 Extras

| | Download |
|---|---|
| Demo workspace (Shop Checkout API) | [**⬇ `demo-storefront.zip`**](https://github.com/apilivehq/apilive/releases/latest/download/demo-storefront.zip) |
| Checksums | [`SHA256SUMS.txt`](https://github.com/apilivehq/apilive/releases/latest/download/SHA256SUMS.txt) (and a `.sha256` next to every file) |

Every file has a `.sha256` next to it, and `SHA256SUMS.txt` lists them all. Check a download
before you run it:

- macOS: `shasum -a 256 -c SHA256SUMS.txt --ignore-missing`
- Linux: `sha256sum -c SHA256SUMS.txt --ignore-missing`
- Windows (PowerShell): `Get-FileHash .\api-windows-x64.zip` and compare the hash with the line in
  `SHA256SUMS.txt`

The **macOS app is signed and notarized by Apple**, so it opens with a plain double-click.

## Install the app (macOS)

1. Open the `.dmg` and drag **api.live** to **Applications**.
2. Double-click **api.live** to launch — that's it. The app is signed with an Apple Developer ID and
   notarized by Apple, so macOS opens it without a warning.

On **Windows and Linux**, the desktop app isn't built in this release yet — use the `api` CLI below.

## Install the CLI from a binary

Easiest is `npm i -g @apilivehq/cli` or `brew install apilivehq/tap/api-live-cli` (above). To install
from a release archive instead: the CLI is one binary, `api`. Each archive holds `api` (`api.exe` on
Windows), `LICENSE.md` and `THIRD-PARTY-NOTICES.md`.

macOS:

```bash
# Apple silicon (use api-darwin-x64.tar.gz on an Intel Mac)
curl -fLO https://github.com/apilivehq/apilive/releases/latest/download/api-darwin-arm64.tar.gz
tar xzf api-darwin-arm64.tar.gz
sudo mv api /usr/local/bin/
api --version
```

Downloaded with `curl`, the binary is not quarantined. If you downloaded the tarball with a browser
and macOS refuses to run `api`, run `xattr -d com.apple.quarantine /usr/local/bin/api`.

Linux:

```bash
# x64 (use api-linux-arm64.tar.gz on arm64)
curl -fLO https://github.com/apilivehq/apilive/releases/latest/download/api-linux-x64.tar.gz
tar xzf api-linux-x64.tar.gz
sudo mv api /usr/local/bin/
api --version
```

Windows (PowerShell):

```powershell
curl.exe -fLO https://github.com/apilivehq/apilive/releases/latest/download/api-windows-x64.zip
Expand-Archive api-windows-x64.zip -DestinationPath "$env:LOCALAPPDATA\api.live-cli"
# add that folder to your PATH (Settings → System → About → Advanced system settings →
# Environment Variables), open a new terminal, then:
api --version
```

## Use it as an MCP server

The MCP server is built into the CLI — installing `api` (above) is all you need. `api mcp` starts a
Model Context Protocol server over stdio that gives an AI agent 61 tools to run requests, run saved
load tests, read Last Known Good, discover APIs in a codebase, design the OpenAPI spec and run the
simulator.

Point your agent at it by adding this to its MCP config (the `api` binary must be on your `PATH`):

```json
{
  "mcpServers": {
    "apilive": {
      "command": "api",
      "args": ["mcp"]
    }
  }
}
```

- **Claude Desktop / Claude Code:** add the block above to the MCP settings (Claude Code:
  `claude mcp add apilive -- api mcp`).
- **Cursor / Windsurf:** add the same block to the editor's MCP configuration.

Run `api mcp --help` for transport and logging options. Nothing leaves your machine except the
requests you ask it to send.

## System requirements

- **Desktop app** — **macOS** 11 Big Sur or later, Apple silicon or Intel (tested on macOS 14
  Sonoma). Windows and Linux desktop builds are not in this release yet.
- **CLI** — macOS (x64, arm64), Linux (x64, arm64) and Windows (x64).
- Disk: about 70 MB for the universal macOS app (holds both architectures); about 30 MB for the CLI.
- Optional: Node.js or Bun on your `PATH` for request scripts; Git if you want to version your workspace.

## Quick start with the demo API

The demo workspace is a small checkout API: an OpenAPI spec, a simulator service that answers it,
saved requests and an end-to-end flow (log in → cart → order → refund).

```bash
curl -fLO https://github.com/apilivehq/apilive/releases/latest/download/demo-storefront.zip
unzip demo-storefront.zip && cd checkout

api mock --list          # the "Shop Checkout API" simulator service
api mock                 # start it (http://127.0.0.1:4010/v2); leave it running

# in a second terminal, same folder:
api flow run checkout    # the end-to-end flow against the simulator
```

In the app: **File → Open Workspace…** (⌘O; Ctrl+O on Windows and Linux), pick the `checkout`
folder, then start the simulator from the Simulator screen and press ⌘↵ (Ctrl+Enter) on any request.
⌘/ (Ctrl+/) lists every shortcut.

On your own project: `api init .` creates `.apilive/` in your repo, and `api index` finds the
endpoints in your codebase. `api --help` lists every command.

## Docs and help

- Website: https://api.live
- In the app: **Help** menu, and ⌘/ (Ctrl+/) for shortcuts. **Help → Copy Diagnostics** copies versions and
  workspace counts for a bug report (never values or secrets).
- CLI: `api --help`, `api <command> --help`
- Release notes: [CHANGELOG.md](CHANGELOG.md)

## Report a bug or ask for a feature

[Open an issue](https://github.com/apilivehq/apilive/issues/new/choose). Security problems: please
do **not** open a public issue; see [SECURITY.md](SECURITY.md).

## Privacy

api.live has no account, no cloud and no telemetry. It talks only to the hosts you send requests to
and the integrations you configure.

## License

Free to use, including commercially; all rights reserved. See [LICENSE.md](LICENSE.md). Bundled
open-source components and their licenses: `THIRD-PARTY-NOTICES.md` in the app and in each CLI archive.
