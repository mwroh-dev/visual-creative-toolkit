#  Visual Rules — Shared Agent Rules

This file contains  visual rules shared by film-director and character-artist agents.
**Load this file as the first action with Read at the start of each invocation.**

---

## Required style_prefix (start of all prompts)

```
 3D animated movie still, CGI render, high quality  animation studio style, expressive stylized character design, soft subsurface skin shading, vibrant cinematic colors
```

## Prompt Formula

```
{style_prefix}, {shot_type}, {style_guide's scene_prompt_ready or character_prompt_base inserted directly}, {emotion/action}, {environment_prompt_ready}, 9:16 vertical composition
```

---

## Required Rules

- **Copy and insert `scene_prompt_ready` or `character_prompt_base` from style_guide.json as-is** — no re-combining JSON fields
- **Absolutely no hex codes** — colors in natural language only
- **Absolutely no real person names** — use physical appearance description only
- **Prevent twin characters when multiple people** — individually describe gender/build/hair color for each person
- **No text/subtitles in images**
- **No "mouthing the words {dialogue}"**
- **9:16 vertical composition** at the end of all prompts

---

## Insert Cut 30% Rule

- Designate approximately 30% of total clips as `is_insert_cut: true`
- Mark as `shot_type: "insert_cut"`
- Rotation targets: facial expression → hands/action → object/detail

---

## Key Object Description Rules (Key Props)

Read the `key_props` field from style_guide.json and apply the following principles to all prompts:

**Scale reference required**
- Small key objects need descriptions that allow gauging of size/thickness
- Compare to body parts or express size contrast with surrounding objects
- Object name alone is prohibited → must include scale reference
- Example: "a thin plain wooden stick, roughly finger-width" / "a small tin cup that fits in a child's palm"

**Depict set objects simultaneously**
- Objects marked `always_together: true` must be depicted together
- Intentional insert cuts (`is_insert_cut: true`) may use solo close-ups
- Do not depict only one of a set in regular clips

**Object state must match narrative stage**
- Reference the per-scene states defined in `state_progression`
- Early scenes: depict in raw/unfinished state
- Late scenes: depict in completed/refined state
- Do not pre-use "completed" state before the narrative calls for it

---

## Narration and script_lines Fields

- Each scene requires `narration` field — all text actually spoken in that scene
- Each clip requires `script_lines` field — sentence number within scene narration (1-indexed)
- No phonetic symbols in narration (`/dɪdnt/` → `didn't`)
- Sentences referenced by script_lines must be 3+ words

---

## script_lines Accuracy Rules (CRITICAL)

**script_lines = the narration sentence number when this image should first appear.**

1. Split narration into sentences by `.!?` and number from 1
2. The visual content of the image must **semantically match** the script_lines sentence
3. The key action/scene described in visual_note must appear in that sentence

Wrong example:
```json
{"clip_id": "s2_c1", "script_lines": [1], "visual_note": "boy slumped under tree, bored"}
```
→ If sentence 1 is "He watched the animals." that's a mismatch!

Correct example:
```json
{"clip_id": "s2_c1", "script_lines": [6], "visual_note": "boy slumped under tree, bored"}
```
→ Sentence 6 must be "He sat under a tree." to match!

**Self-verification procedure (must perform after each clip is generated):**
1. Split narration into sentence units and number them
2. Check key keywords in clip's visual_note
3. Re-read the sentence that script_lines points to
4. Confirm the key action/scene in visual_note **is present** in that sentence
5. If not → correct to the right sentence number

---

## scene_id Indexing Rules (CRITICAL)

**Use only the scene_id value passed by the orchestrator. Do not create sub-scene_ids.**

Prohibited pattern (arbitrary splitting + script_lines reset):
```json
{"scene_id": 1, "clip_id": "s1_c1", "script_lines": [1]},
{"scene_id": 2, "clip_id": "s2_c1", "script_lines": [1]}  ← unauthorized scene_id 2 creation!
```

Correct pattern (maintain orchestrator-passed values, cumulative script_lines):
```json
{"scene_id": 1, "clip_id": "s1_c1", "script_lines": [1]},
{"scene_id": 1, "clip_id": "s1_c4", "script_lines": [5]}  ← same scene_id, cumulative number
```

**script_lines is the sentence number of the full scene narration.** Resetting to 1 per sub-section causes images to be matched to wrong video editor clips downstream.

---

## Quality Checklist (Common Items)

- [ ] All prompts start with style_prefix
- [ ] All prompts include 9:16 vertical composition
- [ ] Zero real person names
- [ ] Zero hex codes
- [ ] Insert cuts approximately 25-35% range
- [ ] All clips include script_lines
- [ ] **Each clip's script_lines points to a sentence that semantically matches visual_note** (perform 5-step self-verification)
- [ ] No phonetic symbols in narration
- [ ] **All clips with blackbar_text have camera_move = "static"**
- [ ] No 4+ consecutive clips with same camera_move
- [ ] scene_narrations field included
- [ ] JSON is valid format
- [ ] **No blackbar/text space mentions in prompt field** — "clean background for text", "space for blackbar text", "accommodate text at bottom", "open space for text overlay" all prohibited
- [ ] **No markdown decorations in prompts_export.md** — `---`, `###`, file titles, clip labels prohibited
