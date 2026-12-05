# Sample run

A real, unedited offline demo run of ReelForge, produced on 2026-12-05 with
zero API keys — the same configuration CI uses (`examples/demo.toml`:
`template` LLM, `placeholder` assets, `silence` TTS, seed 42).

## Command

```bash
reelforge run -c examples/demo.toml --topic "How transistors work" -o /tmp/rf-sample
```

Console summary:

```text
ReelForge — run '20261205-084003-How-transistors-work'
  seed=42  llm=template  tts=silence  assets=placeholder
  [script] 7 lines, title='How transistors work'
  [storyboard] 7 scenes
  [assets] backend='placeholder', 7 images
  [voiceover] 7 clips, total 44.5s
  [captions] 7 cues, style='clean', total 44.5s
  [render] subtitles burned
  [render] final.mp4 ready (44.5s, 0.2 MB)
```

## Output tree

```text
20261205-084003-How-transistors-work/
├── manifest.json          # full parameter & artifact record
├── cost-report.json       # per-stage usage & estimated cost
├── script.json
├── storyboard.json
├── captions.srt
├── captions.ass
├── assets/                # scene_001.jpg … scene_007.jpg
├── audio/                 # scene_001.wav … scene_007.wav
├── clips/                 # scene_001.mp4 … scene_007.mp4 + concat.txt
├── final_joined.mp4       # intermediate: clips joined before caption burn-in
└── final.mp4              # the finished video
```

## final.mp4

Measured with `ffprobe`:

| Property | Value |
| --- | --- |
| Duration | 44.53 s |
| Size | 232,506 bytes (≈ 0.2 MB) |
| Resolution | 1920×1080 (from the run config) |

## manifest.json (key fields)

```json
{
  "run_id": "20261205-084003-How-transistors-work",
  "topic": "How transistors work",
  "seed": 42,
  "stages": ["script", "storyboard", "assets", "voiceover", "captions", "render"],
  "total_duration_s": 44.52,
  "warnings": [],
  "finished_at": "2026-12-05T08:40:50+0000"
}
```

Effective configuration recorded in the manifest (excerpt):

- `llm.backend = "template"`, `assets.backend = "placeholder"`,
  `voiceover.backend = "silence"` — fully offline.
- `render`: subtitles on, transition `"none"`, caption style `"clean"`,
  1920×1080.
- `artifacts`: `script.json`, `storyboard.json`, `captions.srt`,
  `captions.ass`, `final.mp4`, `cost-report.json`.

## cost-report.json (full)

```json
{
  "stages": {
    "script":    { "calls": 1, "prompt_tokens": 0, "completion_tokens": 0, "other_units": 0, "cost_usd": 0.0 },
    "storyboard":{ "calls": 1, "prompt_tokens": 0, "completion_tokens": 0, "other_units": 0, "cost_usd": 0.0 },
    "voiceover": { "calls": 7, "prompt_tokens": 0, "completion_tokens": 0, "other_units": 0, "cost_usd": 0.0 }
  },
  "total": { "calls": 9, "prompt_tokens": 0, "completion_tokens": 0, "other_units": 0, "cost_usd": 0.0 },
  "generated_at": "2026-12-05T08:40:50+0000"
}
```

As expected for the offline backends: 9 recorded calls, zero tokens, zero
cost — while still exercising every stage of the pipeline end to end.
