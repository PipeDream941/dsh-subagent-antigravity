# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org).

## [Unreleased]

### Fixed

- Windows auto-detection now searches the official installer location
  `%LOCALAPPDATA%\agy\bin` (plus `%APPDATA%\npm` and `~/AppData/Local/agy/bin`),
  so a desktop launcher without the CLI on `PATH` still finds `agy.exe`.
- The "not found" error now prints the PowerShell install command on Windows
  instead of the bash one.
- The default `model` no longer names a retired catalogue entry. `agy models`
  rotates per account, so the default is documented as a starting point and a
  rejected model is classified as `category: model` with a hint to re-read
  `agy models`.

## [0.1.0] - 2026-10-19

### Added

- `subagent_antigravity` delegation tool: runs the official Google Antigravity
  CLI (`agy --print --output-format stream-json`) as a one-shot, out-of-process
  coding subagent in the parent workspace.
- Provider registered as `antigravity` on `ctx.subagents`; out-of-process
  capability advertisement, no inherited parent context.
- Automatic `agy` discovery: configured path, `PATH`, and the official installer
  location `~/.local/bin` plus Homebrew/npm-global fallbacks; Windows candidate
  names (`agy.exe`, `agy.cmd`, `agy.bat`).
- Configuration schema with defaults: `providerName`, `command`, `model`
  (default `gemini-4-neon-high`), `effort`, `mode`, `skipPermissions`,
  `sandbox`, `timeoutMs`, `disposeGraceMs`, `env`, `extraArgs`.
- Run layer: NDJSON event parsing (`init` / `step_update` / `result`), final
  answer selection, terminal status mapping, timeout and cancellation handling,
  permission-denied detection, and fixed safe diagnostics that never carry
  stderr, paths or credentials.
- Bilingual documentation (English / 中文), `npm run smoke` end-to-end check
  against a real Antigravity CLI, and 34 unit tests.
