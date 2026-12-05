# Changelog

All notable changes to **Biubiu** desktop installers, headless CLI, MCP server, and web preview portal are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Multi-platform `meta.json` (`platforms.windows` & `platforms.mac`) release metadata and GitHub Releases distribution (`leon2017/heybiubiu`).

## [0.1.0] - 2026-12-05

### Added

- **Canvas Engine & 3D Viewport**: GPU-accelerated vector canvas powered by CanvasKit Skia WASM (`R-Tree` spatial index, Skia Paragraph rich text, non-destructive booleans, Display-P3) and Three.js WebGL 3D projection with GLB 2.0 export.
- **Project Mode & `.biu` Workspaces**: Structured workspaces (`biubiu.project.yaml`, `DESIGN.md`, shared design tokens, DAG component libraries) alongside portable self-contained `.biu` ZIP archives.
- **Eight Built-in Domain Plugins**: `biubiu.ui-design`, `biubiu.slides-deck` (`.pptx`), `biubiu.poster-social`, `biubiu.brand-logo` (WebGL PBR), `biubiu.packaging-dieline` (`DIE_CUT` / `DIE_CREASE` / `BLEED`, DXF / CFF2), `biubiu.interior-floorplan` (`1:20`–`1:100`, BOM `.csv`, DXF), `biubiu.print-editorial` (CMYK PDF/X-4), and `biubiu.illustration` (vector brushes & bitmap-to-SVG).
- **BYOK AI Orchestration**: Local CLI harness auto-discovery for Claude Code, OpenAI Codex, OpenCode, Antigravity (`agy`), Pi Agent, and Cursor Agent, plus Custom HTTP BYOK endpoints encrypted with Windows DPAPI / macOS Keychain via Electron `safeStorage`.
- **Dual-Mode MCP & Standalone CLI**:
  - Desktop Live Canvas MCP exposing 19 built-in tools plus domain plugin tools over a local stdio bridge with one-click setup for 11 external IDEs and CLIs.
  - Pure-Node Biubiu CLI featuring 38 headless commands (`new`, `exec`, `batch`, `lint`, `render`, `export`, `code-sync`, `init-agent`, etc.) and 12 standalone stdio MCP tools (`biubiu mcp`).
- **Desktop Security & Multi-Platform Packaging**:
  - Windows x64 NSIS signed installer (`Biubiu Setup 0.1.0.exe`) with all 7 Electron Security Fuses hardened (`RunAsNode` disabled, encrypted cookies, ASAR integrity).
  - macOS Universal DMG & ZIP (`Biubiu-0.1.0-universal.dmg`) supporting Apple Silicon and Intel with Hardened Runtime, Apple Developer ID signature, and notarization.
- **Web Read-Only Share Portal & 9-Locale i18n**: Read-only `/s/:token` snapshot viewer with threaded annotations and ACL controls (up to 25 MiB per snapshot), PKCE desktop auth flow, and runtime switching across 9 locales (`en`, `zh-CN`, `zh-TW`, `ja`, `fr`, `es`, `pt-BR`, `cs`, `id`).
