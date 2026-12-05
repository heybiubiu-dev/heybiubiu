# Biubiu Releases & Changelog (`leon2017/heybiubiu`)

Official distribution hub for **Biubiu** desktop installers, SHA-256 verification manifests, and release changelogs.

- **Latest Releases**: <https://github.com/leon2017/heybiubiu/releases/latest>
- **All Releases**: <https://github.com/leon2017/heybiubiu/releases>
- **Release Notes**: [CHANGELOG.md](./CHANGELOG.md)

## Desktop Installers & Developer Tools

| Deliverable | Artifact / Entry | Architecture / Runtime | Notes |
|---|---|---|---|
| **Windows Desktop** | `Biubiu Setup 0.1.0.exe` | Windows x64 (`nsis`) | Signed installer; 7/7 Electron Security Fuses hardened; OS DPAPI credential protection; auto-update |
| **macOS Desktop** | `Biubiu-0.1.0-universal.dmg` / `.zip` | Apple Silicon + Intel (`universal`) | Hardened Runtime; Apple Developer ID signed & notarized; auto-update |
| **Biubiu CLI** | `biubiu` (Standalone CLI) | Node.js `>= 20` (Win / macOS / Linux) | 38 standalone pure-Node commands with CanvasKit Skia WASM & zero Electron |
| **Biubiu MCP** | `biubiu mcp` & Desktop Live MCP | Stdio JSON-RPC 2.0 | 12 standalone headless CLI tools + 19 desktop live-canvas tools across 11 IDEs |

## SHA-256 Verification

Download `SHA256SUMS.txt` or `meta.json` from any release tag and compare checksums alongside the official digital signature:

```powershell
# Windows x64 (PowerShell)
Get-FileHash ".\Biubiu Setup 0.1.0.exe" -Algorithm SHA256
```

```bash
# macOS Universal (Terminal)
shasum -a 256 "./Biubiu-0.1.0-universal.dmg"
```

## Quick Headless CLI & MCP Setup

```bash
# Create or lint a .biu canvas document
biubiu new hero-studio.biu --width 1440 --height 900
biubiu lint hero-studio.biu --strict --json

# Install Biubiu CLI skill for your AI coding agent
biubiu init-agent --agent claude --scope project

# Render offscreen preview or start 12-tool headless stdio MCP server
biubiu render hero-studio.biu --out preview.png --scale 2
biubiu mcp --project ./design-workspace
```
