# edex CLI

Signed, prebuilt binaries for **[edex](https://tryedex.com)** — an MCP server + CLI
that turns PDFs into a navigable filesystem of markdown sections, tables, and
figures for AI agents.

This repository holds **only the published release binaries**. The source is private.

## Install

**macOS / Linux**

```sh
curl -fsSL https://tryedex.com/install.sh | sh
```

**Windows (PowerShell)**

```powershell
irm https://tryedex.com/install.ps1 | iex
```

The installer downloads the binary for your platform from the latest
[release](https://github.com/edexian/edex-cli/releases/latest), verifies it
(minisign signature, with a SHA-256 fallback), and installs it to `~/.local/bin`
(`%LOCALAPPDATA%\edex` on Windows). Then run `edex login`.

## Platforms

`edex-macos-arm64` · `edex-macos-x86_64` · `edex-linux-x86_64` · `edex-linux-arm64` · `edex-windows-x86_64.exe`

## Manual verification

Each release attaches a `SHA256SUMS` file and a `.minisig` signature per asset:

```sh
minisign -Vm edex-macos-arm64 -P <edex minisign public key>   # signature
sha256sum -c SHA256SUMS                                        # or checksum
```

## Docs

<https://tryedex.com>
