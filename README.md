# ReelForge

> Topic in, MP4 out — deterministically.

[![CI](https://img.shields.io/github/actions/workflow/status/timyan7826-stack/reelforge/ci.yml?branch=main&label=CI)](https://github.com/timyan7826-stack/reelforge/actions)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue)](#)
[![dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

**English** | [简体中文](README.zh-CN.md)

ReelForge is an open-source, **deterministic-first** AI short-video generation engine. Give it a topic, it runs a six-stage pipeline — **script → storyboard → assets → voiceover → captions → render** — and produces a ready-to-publish MP4. Every stage is a swappable step and every backend is pluggable, so you get reproducible output, batch-friendly consistency, and auditable cost.

Unlike one-shot "topic-to-video" black boxes, ReelForge is built for people who need **control**: content teams, educators, indie creators, and marketers who produce video in volume with a consistent style.

![pipeline](docs/pipeline.svg)

## Why ReelForge?

Most AI-video tools are impressive demos that fall apart in production:

- **No reproducibility** — run the same topic twice, get a different video every time.
- **Vendor lock-in** — script, voice, and visuals are hardwired to one cloud provider.
- **No batch story** — you can't produce 20 videos in a consistent style.
- **Invisible cost** — you only find out what a run cost after the invoice.

ReelForge answers each one:

| Pain point | ReelForge solution |
| --- | --- |
| Unstable output | Fixed seed + full manifest of every run; same topic ⇒ same pipeline, same artifacts |
| Vendor lock-in | Pluggable backends for LLM (OpenAI-compatible / offline), TTS, and assets |
| No batch workflow | One config, N topics; identical stage wiring across a batch |
| Hidden cost | A per-run `cost-report.json` breaks down tokens, calls and estimated USD per stage |

## Pipeline

```
topic
  │
  ▼
[1] Script        LLM writes a short spoken script (title + lines)
  ▼
[2] Storyboard    each line → a concrete visual scene description
  ▼
[3] Assets        per-scene background image (pexels / picsum / local / placeholder)
  ▼
[4] Voiceover     per-scene narration WAV (TTS / offline placeholder)
  ▼
[5] Captions      SRT + styled ASS built from the probed timeline
  ▼
[6] Render        ffmpeg composites clips → burns captions → mixes BGM → MP4
```

## Quick start

Requirements: **Python ≥ 3.11** and **ffmpeg** on your `PATH`. That's it — ReelForge ships with **zero Python dependencies**.

```bash
# 1. install
pip install -e .

# 2. write a config
reelforge init          # creates config.toml

# 3. run — works out of the box with NO API keys (offline demo mode)
reelforge run -c config.toml --topic "How transistors work"
```

Offline demo mode uses the `template` LLM, `placeholder` assets and `silence` TTS, so you can validate the whole pipeline and inspect the artifacts before spending a cent.

```bash
# 4. point it at real backends (edit config.toml), then re-run
reelforge run -c config.toml --topic "How transistors work"
```

Every run lands in `output/<run_id>/`:

```
output/<run_id>/
├── manifest.json      # full parameter & artifact record (reproducibility)
├── cost-report.json   # per-stage usage & estimated cost
├── script.json
├── storyboard.json
├── assets/scene_001.jpg ...
├── audio/scene_001.wav ...
├── captions.srt / captions.ass
├── clips/scene_001.mp4 ...
└── final.mp4          # the finished video
```

### Sample output

A complete offline demo run — every artifact, the manifest and the cost
report — is documented in [docs/sample-run.md](docs/sample-run.md).

## Use it from your AI agent (Muse / Claude Code / Codex)

ReelForge ships as an [Agent Skill](https://agentskills.io) in
[`skills/reelforge/`](skills/reelforge/). Point your agent at this repo and
ask it to install the skill, or drop the folder into your agent's skills
directory yourself:

```bash
git clone https://github.com/timyan7826-stack/reelforge.git
# Claude Code:  cp -r reelforge/skills/reelforge ~/.claude/skills/
# Muse:         ask Muse to install the skill from this repo
```

Then just say what you want:

> "Make me a vertical short video about why the sky is blue."
> 「帮我做一条竖屏短视频，主题是为什么天空是蓝色的。」

The skill runs the pipeline locally and offline by default — no API keys,
$0 per video, same topic + seed reproduces the same MP4. Offline mode uses
a template script, placeholder images and silent narration with burned-in
captions; it proves the pipeline end to end rather than producing a
polished AI video. Real script writing and voiceover are opt-in with your
own OpenAI-compatible key — see
[`skills/reelforge/references/config-recipes.md`](skills/reelforge/references/config-recipes.md).

## Configuration

One TOML file drives everything. See [`examples/config.example.toml`](examples/config.example.toml).

```toml
[llm]
backend = "openai"      # openai | template          (template = offline demo)
model = "gpt-4o-mini"   # any OpenAI-compatible model id
base_url = ""           # optional: DeepSeek / Moonshot / Ollama bridge
api_key = ""            # or export OPENAI_API_KEY

[assets]
backend = "placeholder" # placeholder | picsum | pexels | local

[voiceover]
backend = "silence"     # openai | silence

[render]
subtitles = true
bgm = ""                # optional background music file
width = 1920            # output width px (1080 for 9:16 vertical)
height = 1080           # output height px (1920 for 9:16 vertical)

[reproducibility]
seed = 0                # 0 = seed derived from topic (deterministic per topic)
```

## Batch production

The pipeline is config-driven and stateless between runs, so batching is a built-in command — one topic per line in a file:

```bash
reelforge batch -c config.toml --topics-file topics.txt
```

```text
# topics.txt — blank lines and # comments are ignored
How transistors work
Why the sky is blue
The history of the internet
```

All runs share the same wiring (same LLM, same TTS voice, same render settings) → consistent style across the batch, with an auditable cost report per video.

## Bring your own backend

Backends are plain classes. Add yours in one file:

- **LLM**: subclass `LLMBackend.complete()` → script & storyboard.
- **TTS**: subclass `TTSBackend.synthesize()` → per-scene narration.
- **Assets**: add a source in `AssetsStage` → per-scene background.

OpenAI-compatible endpoints (DeepSeek, Moonshot, Ollama's OpenAI bridge, ...) work with the built-in `openai` backend via `base_url`.

## Roadmap

**Done**

- [x] `batch` subcommand with a topics file
- [x] Scene transitions (xfade / acrossfade) between clips
- [x] Caption style presets
- [x] Configurable output resolution, including vertical 9:16 (1080×1920)
- [x] `picsum` assets backend — real photos, no API key, deterministic per seed

**Planned**

- [ ] Word-level karaoke caption highlighting
- [ ] Local-first video backend (ComfyUI / local models) as an assets source
- [ ] Video instead of still-image scenes (text-to-video or clip packs)
- [ ] Per-topic budget caps and a batch-level cost roll-up for `batch` runs

## Development

```bash
pip install -e ".[dev]"
pytest
```

CI runs the unit tests plus a full **offline end-to-end render** on every push — proof that the pipeline produces a real `final.mp4` from scratch.

## License

[MIT](LICENSE)
