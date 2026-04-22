# Sentence Drill — Pipeline

> Produces high-volume sentence drill videos using an A-A-B-B dialogue pattern.
> Each episode covers multiple everyday situations with multiple speaker combinations.
> Modules: `content-gen-topic` → `content-gen-dialogue` → `cdp-electron-app` (video editor TTS) →
> `video-producer`.

---

## Module Flow

```mermaid
flowchart LR
    A[content-gen-topic] -->|situations.json| B[content-gen-dialogue]
    B -->|dialogue_script.json| C[cdp-electron-app]
    C -->|tts_project| D[video-producer]
```

---

## Hand-off Table

| From module | To module | File / data passed | Format |
|-----------|---------|-------------------|--------|
| `content-gen-topic` | `content-gen-dialogue` | `situations.json` — array of micro-situation objects: `{ id, scene_label, context_note, speaker_a_role, speaker_b_role }`. Typically 8–12 situations per episode | JSON |
| `content-gen-dialogue` | `cdp-electron-app` | `dialogue_script.json` — array of entries: `{ situation_id, speaker, line, style: "extreme|normal" }`. A-A-B-B pattern: Speaker A says line in target language, Speaker A repeats in slightly varied phrasing, Speaker B responds, Speaker B restates. 8 lines per situation | JSON |
| `cdp-electron-app` | `video-producer` | `tts_project` — video editor project file with all TTS clips generated, long clips split at sentence-end markers. Metadata: clip count, total duration | project file |
| `video-producer` | — | `final_project` — assembled video project ready for export | project file |

---

## Optional vs Required Modules

| Module | Required? | Notes |
|------|-----------|-------|
| `content-gen-topic` | **Optional** | Can be replaced by manually writing `situations.json` directly; useful for pre-planned topic series |
| `content-gen-dialogue` | Required | Core sentence generation |
| `cdp-electron-app` | Required | video editor TTS generation |
| `video-producer` | Required | Final assembly |

---

## Key Pattern: A-A-B-B Dialogue Format

Each situation produces 8 lines following a strict pattern:

```
[Speaker A — sentence]
[Speaker A — variation / restatement]
[Speaker B — response]
[Speaker B — variation / restatement]
[Speaker A — sentence]
[Speaker A — variation / restatement]
[Speaker B — response]
[Speaker B — variation / restatement]
```

**Sentence style constraints**: Extreme brevity (5–15 characters per sentence). Natural spoken
language, not textbook grammar.

**Serial generation**: Multiple episode topics can be queued and generated back-to-back without
manual intervention between episodes. Pass a space-separated topic list:

```bash
bash scripts/serial_generate.sh cafe office market pharmacy
```

---

## Estimated Runtime per Step

| Module | Estimated runtime | Bottleneck |
|------|------------------|-----------|
| `content-gen-topic` | 3–8 min | LLM research pass |
| `content-gen-dialogue` | 5–15 min | 8 sentences × N situations; serial generation multiplies linearly |
| `cdp-electron-app` | 15–30 min | video editor TTS generation; includes long-clip detection and splitting |
| `video-producer` | 3–8 min | Minimal: sentence drill videos have no images to insert |

**Total estimated: 30–60 minutes per episode** (serial: approximately linear scaling)

---

## Speaker Pool

Speakers are drawn from `data/speaker_pool.json`:

```json
{
  "speakers": [
    { "id": "A", "gender": "female", "age": "20s", "role": "learner" },
    { "id": "B", "gender": "male",   "age": "30s", "role": "native"  }
  ]
}
```

Rotating speaker combinations across episodes creates variety while keeping the A-A-B-B
pedagogical structure intact.
