# Longform Faceless — Pipeline

> Produces a long-form video (8–15 min) from a blank research brief to a finished
> video project file. Modules: `research-isolated` → `script-architect` → `visual-style-guide` →
> `visual-director` → `cdp-web-automation` → `audio-subtitle-sync` → `video-producer`.

---

## Module Flow

```mermaid
flowchart LR
    A[research-isolated] -->|topic_selection.md| B[script-architect]
    B -->|final_script.md| C[visual-style-guide]
    C -->|style_guide.json| D[visual-director]
    D -->|image_prompts.json| E[cdp-web-automation]
    E -->|output/*.png| F[audio-subtitle-sync]
    F -->|merged.srt + merged.mp3| G[video-producer]
```

---

## Hand-off Table

| From module | To module | File / data passed | Format |
|-----------|---------|-------------------|--------|
| `research-isolated` | `script-architect` | `topic_selection.md` — winning topic with evidence summary, key angles, viral hook candidates, and judge scores | Markdown |
| `script-architect` | `visual-style-guide` | `final_script.md` — full narration script, scene breakdown, character description, tone guide | Markdown |
| `visual-style-guide` | `visual-director` | `style_guide.json` — character appearance fields (specific colors, costume, expression), environment palette, key props with state progression, negative prompt seeds | JSON |
| `visual-director` | `cdp-web-automation` | `image_prompts.json` — array of scene objects: `{ scene_id, script_lines, narration, style_prefix, prompt, shot_type, insert_cut: bool }` | JSON |
| `cdp-web-automation` | `audio-subtitle-sync` | `output/*.png` — downloaded generated images, one file per scene (naming: `scene_001.png` … `scene_N.png`) | PNG files |
| `audio-subtitle-sync` | `video-producer` | `merged.srt` + `merged.mp3` — word-level forced-alignment subtitle file and concatenated narration audio | SRT + MP3 |
| `video-producer` | — | `project file` — assembled video project with TTS, images, subtitles inserted | project file |

---

## Optional vs Required Modules

| Module | Required? | Notes |
|------|-----------|-------|
| `research-isolated` | Required | Provides viral evidence base; skipping produces weaker hooks |
| `script-architect` | Required | Core content |
| `visual-style-guide` | **Optional** | Skip if using a previously established character sheet; pass `style_guide.json` directly to `visual-director` |
| `visual-director` | Required | Generates image prompts |
| `cdp-web-automation` | Required | Image generation |
| `audio-subtitle-sync` | Required | Forced-alignment SRT; skip only if doing manual subtitles |
| `video-producer` | Required | Final assembly |

---

## Estimated Runtime per Step

| Module | Estimated runtime | Bottleneck |
|------|------------------|-----------|
| `research-isolated` | 15–30 min | 3 parallel agents + judge LLM calls; `budget_units=9000` default |
| `script-architect` | 5–10 min | Single LLM pass; longer for 10+ min scripts |
| `visual-style-guide` | 3–5 min | LLM pass |
| `visual-director` | 5–10 min | One prompt per scene; 20–40 scenes typical |
| `cdp-web-automation` | 30–60 min | Image generation rate; ~2 images per prompt × 20–40 scenes |
| `audio-subtitle-sync` | 10–20 min | Aeneas forced alignment + manual review phase |
| `video-producer` | 5–15 min | CDP actions + image insertion; depends on clip count |

**Total estimated: 1.5–2.5 hours** (most of it unattended)
