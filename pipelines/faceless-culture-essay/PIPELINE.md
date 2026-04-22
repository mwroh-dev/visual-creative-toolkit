# Faceless Culture Essay — Pipeline

> Produces a faceless essay-style video on a cultural topic (food, tradition, social
> behavior) using factual research, cinematic character-style images, and narrated audio.
> Modules: `research-factual` → `research-strategy` → `ethics-checker` → `script-architect` →
> `visual-style-guide` → `visual-director` → `cdp-web-automation` →
> `electron-crop-app` → `video-producer`.

---

## Module Flow

```mermaid
flowchart LR
    A[research-factual] -->|research_report.md| B[research-strategy]
    B -->|angle_brief.md| C[ethics-checker]
    C -->|ethics_guide.md| D[script-architect]
    D -->|final_script.md| E[visual-style-guide]
    E -->|style_guide.json| F[visual-director]
    F -->|image_prompts.json| G[cdp-web-automation]
    G -->|raw_images/*.png| H[electron-crop-app]
    H -->|output/*.png| I[video-producer]
```

---

## Hand-off Table

| From module | To module | File / data passed | Format |
|-----------|---------|-------------------|--------|
| `research-factual` | `research-strategy` | `research_report.md` — factual findings with citations, primary claims, data points, viral story candidates (ReAct loop output) | Markdown |
| `research-strategy` | `ethics-checker` | `angle_brief.md` — 3 candidate story angles scored on relatability, causality, learning value; selected angle with reasoning | Markdown |
| `ethics-checker` | `script-architect` | `ethics_guide.md` — 5-category safety review: banned expressions, safe rephrasing alternatives, image generation restrictions for sensitive cultural elements | Markdown |
| `script-architect` | `visual-style-guide` | `final_script.md` — full narration script with hook → build → payoff structure; scene labels; character descriptions; pacing notes | Markdown |
| `visual-style-guide` | `visual-director` | `style_guide.json` — character external sheet (specific colors, clothing, expression states), environment palette, key props with state progression, prompt-ready fields | JSON |
| `visual-director` | `cdp-web-automation` | `image_prompts.json` —  3D style prompts: `{ scene_id, script_lines, narration, style_prefix, prompt, shot_type, insert_cut: bool }` | JSON |
| `cdp-web-automation` | `electron-crop-app` | `raw_images/*.png` — generated images before corner crop | PNG files |
| `electron-crop-app` | `video-producer` | `output/*.png` — cropped final images | PNG files |
| `video-producer` | — | `final_project` — fully assembled video project | project file |

---

## Optional vs Required Modules

| Module | Required? | Notes |
|------|-----------|-------|
| `research-factual` | Required | Factual grounding; prevents hallucinated cultural claims |
| `research-strategy` | **Optional** | Skip for topics with an obvious angle; pass `research_report.md` directly to `ethics-checker` |
| `ethics-checker` | Required | Cultural topics carry higher sensitivity risk |
| `script-architect` | Required | Core narration content |
| `visual-style-guide` | **Optional** | Skip if reusing an established style from a prior episode in the same series |
| `visual-director` | Required | Image prompts |
| `cdp-web-automation` | Required | Image generation |
| `electron-crop-app` | **Optional** | Skip if source images have no corner artifacts requiring removal |
| `video-producer` | Required | Final assembly |

---

## Estimated Runtime per Step

| Module | Estimated runtime | Bottleneck |
|------|------------------|-----------|
| `research-factual` | 10–20 min | ReAct loop with citation verification; depth depends on topic complexity |
| `research-strategy` | 5–10 min | 3-angle scoring pass |
| `ethics-checker` | 2–5 min | LLM safety review |
| `script-architect` | 5–10 min | Single LLM pass |
| `visual-style-guide` | 3–5 min | LLM pass |
| `visual-director` | 5–10 min |  blueprint → scene prompts → `script_lines` sync validation |
| `cdp-web-automation` | 30–60 min | Image generation rate; ~2 candidates per scene |
| `electron-crop-app` | 5–10 min | Set crop region once; batch export |
| `video-producer` | 5–15 min | CDP image insertion |

**Total estimated: 1.5–2.5 hours** (most of it unattended)

---

## Key Pattern: `script_lines` Anchoring

The `visual-director` module embeds a `script_lines` field (1-indexed sentence pointer) in
every entry of `image_prompts.json`. This is the mechanism that allows `video-producer` to insert
each image at its exact clip position without fuzzy text matching:

```json
{
  "scene_id": "scene_007",
  "script_lines": [14, 15],
  "narration": "Every autumn, families gather...",
  "prompt": " 3D cinematic, warm golden light, family gathered around...",
  "shot_type": "medium_wide",
  "insert_cut": false
}
```

The `video-clip-matcher` utility reads `script_lines` to anchor each image to its exact clip
index in the video editor project. This replaced a 146k-token agent call with a deterministic
script.
