# Changelog

All notable changes to ReelForge are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.0] - 2026-12-18

### Added

- Agent Skill package in `skills/reelforge/`: a standard `SKILL.md`
  (Agent Skills format) plus a one-command wrapper
  (`scripts/make_video.py`) so Muse, Claude Code, Codex and other
  skill-compatible agents can turn a topic into a finished MP4 locally —
  offline and free by default, no API keys required.
- `skills/reelforge/references/config-recipes.md`: copy-paste configs for
  offline, picsum, real-LLM, real-TTS, local-assets and Pexels setups.

### Fixed

- `reelforge.__version__` now matches the package version (it still said
  0.1.0 in the 0.2.0 release).

## [0.2.0] - 2026-12-05

### Added

- `batch` subcommand: produce many videos from a topics file (one topic per
  line) with identical stage wiring and a per-run cost report.
- Scene transitions between clips using ffmpeg `xfade` / `acrossfade`.
- Caption style presets for the styled ASS output.
- `picsum` assets backend: real photos with no API key, deterministic per
  seed; the asset seed used for each scene is recorded in the run manifest.
- Configurable output resolution via `render.width` / `render.height`,
  including vertical 9:16 output (e.g. 1080×1920).

### Fixed

- ASS caption timestamps now use centiseconds correctly.

### Documentation

- Roadmap in both READMEs now separates shipped features from planned work.
- Added this changelog, a contributing guide, and a documented sample run
  (`docs/sample-run.md`).

## [0.1.0] - 2026-09-03

### Added

- First release: deterministic, modular, batch-first AI short-video engine.
- Six-stage pipeline — script → storyboard → assets → voiceover → captions →
  render — that turns a topic into a finished MP4.
- Pluggable backends: LLM (OpenAI-compatible / offline `template`), TTS
  (`openai` / `silence`) and assets (`placeholder` / `pexels` / `local`).
- Reproducibility by design: fixed seed plus a full `manifest.json` per run.
- Auditable cost: a per-run `cost-report.json` breaking down usage and
  estimated cost per stage.
- Offline demo mode that runs the whole pipeline with zero API keys.
