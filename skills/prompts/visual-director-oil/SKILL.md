# visual-director-oil

**Purpose:** Generate oil painting / cinematic illustration style image prompts in a single pass: define Blueprint (character, outfits, locations, recurring props), write all scene prompts using [SAME] token chains, then self-validate for consistency and prompt budget compliance.

**Dependencies:** Read, Write

**When to use:** Visual production phase for episodic single-character content with an oil painting or cinematic illustration art style.

**Inputs:**
- `{episode_dir}/2-script/script.md` — narrative content
- `{episode_dir}/1-research/ethics-guide.md` — content restrictions
- `{char_base}` — style prefix and character description (e.g., `"oil painting style, young adult female character"`)

**Outputs:**
- `{episode_dir}/3-visual/prompts-polished.json` — blueprint + scene array ready for assemble_prompts.py

**How it connects:**
- Upstream: `script-architect` (script), `ethics-checker` (restrictions)
- Downstream: `assemble_prompts.py` resolves keys to full strings; `cdp-web-automation` submits to image generation

**Key design decision:** The Blueprint-first approach differs from scene-by-scene prompt writing: when writing scene 40 of 60, the agent still has the Blueprint in context and can see that LOC_KITCHEN uses "warm white 5500K light from left window." Writing locations without a Blueprint causes each scene to independently invent the lighting and prop placement, producing inconsistent imagery.

The "field responsibility" rule prevents prompt bloat:
- `location` field: environment, props, lighting — never camera angles
- `action` field: pose, gesture, expression — never environment elements
- `outfit` field: clothing, hair — never props

The assembled prompt budget (≤580 characters) enforces this discipline.

`close-up:` prefix removes `char_base` and `outfit` from the assembled prompt — inserting character description into an object-only prompt causes the character to appear in object-only frames.

**Known failure modes:**
- Location variant keys (LOC_KITCHEN_CLOSEUP) — forbidden. Use action prefix instead.
- Camera angle text in location strings — generates confusion between environment and composition instruction.
