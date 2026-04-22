# Dialogue Learning — Pipeline

> Produces a content-format video built from multi-situation dialogue scripts.
> Modules: `content-gen-topic` → `ethics-checker` → `script-structure` → `script-architect` →
> `visual-director-oil` → `cdp-web-automation` → `electron-crop-app` →
> `cdp-electron-app` (video editor TTS) → `video-producer`.

---

## Module Flow

```mermaid
flowchart LR
    A[content-gen-topic] -->|topic_brief.md| B[ethics-checker]
    B -->|ethics_guide.md| C[script-structure]
    C -->|structure.md| D[script-architect]
    D -->|final_script.md + style_guide.json| E[visual-director-oil]
    E -->|image_prompts.json| F[cdp-web-automation]
    F -->|raw_images/*.png| G[electron-crop-app]
    G -->|output/*.png| H[cdp-electron-app]
    H -->|tts_project| I[video-producer]
```

---

## Hand-off Table

| From module | To module | File / data passed | Format |
|-----------|---------|-------------------|--------|
| `content-gen-topic` | `ethics-checker` | `topic_brief.md` — selected episode topic, 10 micro-situations, two-speaker scenario, cultural context notes | Markdown |
| `ethics-checker` | `script-structure` | `ethics_guide.md` — 5-category safety review output: banned expressions, safe alternatives, image prompt restrictions, content warnings | Markdown |
| `script-structure` | `script-architect` | `structure.md` — scene-by-scene blueprint: speaker turns per situation, sentence count targets, vocabulary tier, tone alignment | Markdown |
| `script-architect` | `visual-director-oil` | `final_script.md` — complete A-B dialogue script per situation; `style_guide.json` — character sheets for both speakers | Markdown + JSON |
| `visual-director-oil` | `cdp-web-automation` | `image_prompts.json` — oil painting style scene prompts: `{ scene_id, situation_id, prompt, style_prefix, characters_present, negative_prompts }` | JSON |
| `cdp-web-automation` | `electron-crop-app` | `raw_images/*.png` — generated images before corner crop | PNG files |
| `electron-crop-app` | `cdp-electron-app` | `output/*.png` — cropped final images | PNG files |
| `cdp-electron-app` | `video-producer` | `tts_project` — video editor project with TTS audio generated and clips ready for image insertion | project file |
| `video-producer` | — | `final_project` — fully assembled video project | project file |

---

## Optional vs Required Modules

| Module | Required? | Notes |
|------|-----------|-------|
| `content-gen-topic` | Required | Defines the dialogue topic and situation list |
| `ethics-checker` | Required | Safety pass before script generation |
| `script-structure` | **Optional** | Skip for simple topics; pass brief directly to `script-architect` with inline structure guidance |
| `script-architect` | Required | Core dialogue content |
| `visual-director-oil` | Required | Oil painting prompts |
| `cdp-web-automation` | Required | Image generation |
| `electron-crop-app` | **Optional** | Skip if source images have no corner artifacts; pass raw images directly |
| `cdp-electron-app` | Required | video editor TTS generation via CDP |
| `video-producer` | Required | Image insertion and final assembly |

---

## Estimated Runtime per Step

| Module | Estimated runtime | Bottleneck |
|------|------------------|-----------|
| `content-gen-topic` | 5–10 min | LLM topic research pass |
| `ethics-checker` | 2–5 min | LLM safety review |
| `script-structure` | 3–5 min | LLM blueprint pass |
| `script-architect` | 10–20 min | Full A-B dialogue for 8–10 situations |
| `visual-director-oil` | 5–10 min | Oil painting blueprint → scene prompts → validation (3 internal passes) |
| `cdp-web-automation` | 30–60 min | Image generation; ~1–2 per situation |
| `electron-crop-app` | 5–10 min | Manual crop region set once; batch runs automatically |
| `cdp-electron-app` | 20–40 min | video editor TTS generation + progress polling |
| `video-producer` | 5–10 min | CDP image insertion |

**Total estimated: 1.5–3 hours** (most of it unattended)
