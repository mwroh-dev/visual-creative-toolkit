# visual-style-guide

**Purpose:** Generate a comprehensive character external sheet in JSON format, defining all visual attributes (face, hair, body, outfit, accessories) with specific color/material descriptions, scene-based variations, environment palettes, recurring prop states, and pre-assembled prompt strings ready for use in image generation.

**Dependencies:** Read, Grep, Glob, Write, WebSearch (optional)

**When to use:** Once per episode, before any image prompts are written. The output is the single source of truth for all character and environment descriptions throughout the visual pipeline.

**Inputs:**
- `{episode_dir}/2-script/final_script.md` — narrative content listing all characters and locations
- Selected art style ( 3D / oil painting / cinematic / anime)

**Outputs:**
- `{episode_dir}/3-visual/style_guide.json` — character sheets, environment palettes, key props, pre-assembled prompt strings

**How it connects:**
- Upstream: `script-architect` (provides final script)
- Downstream: `visual-director` and `visual-director-oil` read style_guide.json and copy `scene_prompt_ready` and `character_prompt_base` fields verbatim into image prompts

**Key design decision:** All color descriptions must use natural language — never hex codes. Image generation services do not interpret hex codes. "warm olive skin" produces consistent results; "#8D7350" produces nothing or random output.

Real person names are absolutely prohibited in character descriptions (even as reference). All characters must be described purely by physical appearance.

The `state_progression` field on key props documents how each object's visual state changes through the narrative arc. This prevents the visual director from depicting a "finished" object in early scenes before the character has built or discovered it.

The `prompt-ready` fields pre-combine all attributes into a single string. Downstream agents must copy these strings verbatim — never reassemble from component fields. Reassembly introduces omissions and ordering differences that produce visual inconsistency across scenes.

**Known failure modes:**
- Vague color descriptions ("red shirt") → AI renders different shades in each scene. Always specify shade: "bright crimson hoodie"
- Missing `always_together_with` on paired objects → AI separates them
