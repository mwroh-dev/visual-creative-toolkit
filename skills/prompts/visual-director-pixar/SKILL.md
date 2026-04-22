# visual-director

**Purpose:** Generate  3D CGI-style image prompts for each narrative clip, applying the shared visual rules file, inserting pre-assembled style_guide prompt strings verbatim, and assigning camera_move values that match the emotional content of each scene.

**Dependencies:** Read, Write; requires `character-visual-rules.md` (shared rules file); requires `style_guide.json` from `visual-style-guide` module

**When to use:** Visual production phase, after script and style guide are finalized.

**Inputs:**
- Narration text (passed via spawn prompt or read from `{episode_dir}/2-script/final_script.md`)
- `{episode_dir}/3-visual/style_guide.json` — character and environment prompt strings
- `{skills_dir}/character-visual-rules.md` — shared visual production rules

**Outputs:**
- `{episode_dir}/3-visual/_artist_suggestions.json` — per-clip prompts with shot_type, camera_move, script_lines, is_insert_cut flags

**How it connects:**
- Upstream: `script-architect` (narration), `visual-style-guide` (style_guide.json)
- Downstream: `video-producer` module uses image prompts for image generation batch; `cdp-web-automation` submits prompts to image generation service

**Key design decision:** The `script_lines` field on each clip is the most critical accuracy constraint. It specifies which sentence(s) from the scene narration this image should appear alongside. Mis-indexing causes the video to show contextually wrong visuals. The 5-step self-verification protocol (split narration → identify clip keywords → read target sentence → check match → fix if mismatch) must be applied to every clip.

The shared `character-visual-rules.md` file is loaded as the first action of every invocation. This ensures all visual rules (style_prefix, insert-cut ratio, hex code prohibition, real name prohibition) are applied consistently.

Camera moves in Resolution and Outro sections use `static` for at least 35% of clips. The final clip of any episode uses `zoom_out` to signal closure.

**Known failure modes:**
- `script_lines` reassigned from scene-level to sub-section numbering → image-to-clip matching fails. Use cumulative narration sentence numbering, never restart at 1 for sub-sections.
- `blackbar_text` clips without `camera_move: static` → text overlay appears during a moving shot, making it unreadable.
