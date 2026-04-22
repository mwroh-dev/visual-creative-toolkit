# shot-director

**Purpose:** Generate a shot list (20 shots: 10 situations × 2 images each) for a two-character dialogue episode, applying 6 shot types according to a deterministic assignment system that enforces Character A always on LEFT and Character B always on RIGHT.

**Dependencies:** Read, Write, Bash

**When to use:** After dialogue script is complete, before image prompts are generated.

**Inputs:**
- `{episode_dir}/2-script/script.json` — dialogue script (to determine first speaker per situation)
- `{episode_dir}/2-script/episode_characters.json` — A/B character definitions
- `{episode_dir}/1-design/episode_design.json` — micro-situations with settings

**Outputs:**
- `{episode_dir}/2-script/shot_list.json` — 20 shots with shot_type, camera_angle, speaker, emotion, setting, and prompt_components

**How it connects:**
- Upstream: `content-gen-dialogue` (produces script.json), `content-gen-topic` (produces episode_design.json)
- Downstream: `script-pipeline` Stage 3 (consistency-validator checks A=LEFT/B=RIGHT invariant); `visual-prompter` assembles prompts using shot_list data

**Key design decision:** The A=LEFT, B=RIGHT rule is absolute and invariant across all 20 shots. Violating it produces visual inconsistency that editors cannot fix without re-generating all images.

The 6 shot types serve specific compositional purposes:
- `two-shot-wide` — establishes a new location (always used for first shot in each new setting)
- `close-two-shot` — main dialogue shot (chest-up, both characters visible)
- `over-shoulder-A` — camera behind A looking at B (B face visible)
- `over-shoulder-B` — camera behind B looking at A (A face visible)
- `soft-focus-A` — A face close-up with B blurred (emotional emphasis on A)
- `soft-focus-B` — B face close-up with A blurred (emphasis on B)

`img01` uses only `two-shot-wide` or `close-two-shot`. `img02` uses OTS or soft-focus variants. Situations 8 and 10 always use `soft-focus-A` for img02.

The `camera_angle` field alternates between `three-quarter` and `eye-level` across situations. `slight-low-angle` appears when B is leading/explaining; `slight-high-angle` in emotionally vulnerable A moments.

**Known failure modes:**
- Specific neighborhood names or landmarks in setting field — narrows visual reference too tightly; use location category descriptors ("urban convenience store interior")
- `img02` using `close-two-shot` — not allowed; img02 must be a single-character-focused shot
