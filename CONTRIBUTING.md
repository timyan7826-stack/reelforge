# Contributing to ReelForge

Thanks for helping improve ReelForge! This guide covers the basics for
setting up a dev environment, running the tests, and landing a change.

## Development setup

Requirements: **Python ≥ 3.11** and **ffmpeg** on your `PATH`
(the render stage shells out to ffmpeg, and the tests probe media files).

```bash
git clone https://github.com/timyan7826-stack/reelforge.git
cd reelforge
pip install -e ".[dev]"
```

No other setup is needed — ReelForge has zero runtime dependencies, and the
offline demo mode needs no API keys:

```bash
reelforge run -c examples/demo.toml --topic "How transistors work"
```

## Running the tests

```bash
pytest
```

The suite (18 tests) covers the pipeline stages, config handling, captions
and determinism. CI additionally runs a full offline end-to-end render, so
please make sure your change keeps the demo config above working.

## Code style

- Keep the codebase dependency-free: standard library only at runtime.
- Determinism is a feature — anything random must be driven by the run seed
  and recorded in the run manifest.
- Match the style of the surrounding code; stages live under
  `reelforge/stages/`, backends under `reelforge/backends/`.

## Commit messages

We use [Conventional Commits](https://www.conventionalcommits.org/). Recent
history is the best reference:

```text
feat: add batch subcommand, zh-CN README, repo badges, topics example
feat: scene transitions (xfade/acrossfade) + caption style presets; fix ASS centisecond timestamps
fix: <what was broken>
docs: <documentation-only change>
chore(release): <release housekeeping>
```

Keep the subject line short and imperative, and mention user-visible
behaviour changes in the body when they are not obvious from the subject.

## Pull requests

1. Fork the repo and create a topic branch off `main`.
2. Make your change, add or update tests where behaviour changes.
3. Run `pytest` and the offline demo command above; both must pass.
4. Open the PR against `main` with a short description of *what* changed and
   *why*, and link any related issue.

Small, focused PRs are much easier to review than large ones.

## Extending ReelForge: add a backend

Backends are plain classes — see "Bring your own backend" in the README:

- **LLM**: subclass `LLMBackend` and implement `complete()` — used for the
  script and storyboard stages.
- **TTS**: subclass `TTSBackend` and implement `synthesize()` — returns
  per-scene narration audio.
- **Assets**: add a source in `AssetsStage` that produces a per-scene
  background image.

Register the new backend name in the relevant config section, keep it
seed-deterministic, and report usage so the run's `cost-report.json` stays
auditable. A backend that works offline (or degrades gracefully without an
API key) is especially welcome.
