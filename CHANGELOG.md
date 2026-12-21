# Changelog

All notable changes and development notes for **biubiu** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Notice:** No desktop installer has been publicly released yet. Entries below are unpublished internal development notes only. Verified installers for Windows (`win32-x64`, `win32-arm64`) and macOS (`darwin-arm64`, `darwin-x64`) will be posted to [heybiubiu-dev/heybiubiu Releases](https://github.com/heybiubiu-dev/heybiubiu/releases) once approved.

## [Unreleased]

- Distribution alignment for `heybiubiu-dev/heybiubiu` using per-architecture `ReleaseManifestV2` (`meta.json`, `SHA256SUMS`, `SHA256SUMS.sig`).
- Target asset names (not yet published): `biubiu-darwin-arm64.dmg` / `.zip`, `biubiu-darwin-amd64.dmg` / `.zip`, `biubiu-windows-amd64.exe` (+ `.blockmap`), and `biubiu-windows-arm64.exe` (+ `.blockmap`).

## [0.1.0] - Unpublished Internal Development Notes

> These notes describe internal development progress prior to public release. No signed or notarized desktop installer has been published under this version.

### Development Notes

- **Canvas Engine & 3D Viewport**: Vector canvas powered by CanvasKit Skia WASM (`R-Tree` spatial index, Skia Paragraph rich text, non-destructive booleans, Display-P3) and Three.js WebGL 3D projection with GLB 2.0 export.
- **Project Mode & Archives**: Structured local workspaces (`biubiu.project.yaml`, `DESIGN.md`, shared design tokens, DAG component libraries) alongside portable `.biu` ZIP archives.
- **Built-in Domain Plugins**: `biubiu.ui-design`, `biubiu.slides-deck`, `biubiu.poster-social`, `biubiu.brand-logo`, `biubiu.packaging-dieline`, `biubiu.interior-floorplan`, `biubiu.print-editorial`, and `biubiu.illustration`.
- **BYOK AI Orchestration**: Local agent discovery and custom HTTP BYOK endpoints protected via Electron `safeStorage`.
- **MCP & Headless CLI (Internal)**: Local desktop live-canvas MCP bridge and standalone Node CLI tools (public distribution status will be documented per release).
- **Web Read-Only Preview & 9-Locale i18n**: Read-only `/s/:token` snapshot viewer and runtime switching across 9 locales (`en`, `zh-CN`, `zh-TW`, `ja`, `fr`, `es`, `pt-BR`, `cs`, `id`).
