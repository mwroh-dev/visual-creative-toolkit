# visual-prompter

**Purpose:** Generate scene-level image prompts from a script in a single-pass Blueprint → Scenes → Self-Validation workflow, producing a structured JSON file ready for batch image generation.

**Dependencies:**
- Claude agent framework (Read, Write tools)
- `assemble_prompts.py` — resolves blueprint key references to full prompt strings
- `generate_matched.py` — matches assembled prompts to image generation batches
- Upstream: script.json or final_script.md (narrative content)
- Upstream: ethics-guide.md (content restrictions to apply)

**Inputs:**
- `{episode_dir}/2-script/script.md` or `script.json` — episode narrative
- `{episode_dir}/1-research/ethics-guide.md` — banned content list
- `{project_dir}/style_guide.json` (optional) — pre-defined character appearances

**Outputs:**
- `{episode_dir}/3-visual/prompts-polished.json` — fully assembled scene-level image prompts
- `{episode_dir}/3-visual/style_guide.json` — character and environment definitions

**How it connects:**
- Upstream: script-pipeline module (produces script content)
- Downstream: `cdp-web-automation` module (consumes assembled prompt strings for image generation API); `video-producer` module (needs matched image paths)

**Key design decision:** The agent writes a **Blueprint** before writing a single scene. The Blueprint defines all reusable keys: character outfits (`OUTFIT_A`), locations (`LOC_KITCHEN`), subjects (`SUB_DEFAULT`). Scene fields then reference these keys rather than repeating text. `assemble_prompts.py` resolves keys to full text at assembly time.

This separation has two purposes: (1) consistency — changing a location description in one place updates all scenes that reference it; (2) prompt budget control — each field has a character budget (location ≤150 chars, outfit ≤60 chars, action ≤180 chars, assembled total ≤580 chars). By keeping blueprint text short and reusing via keys, the assembled prompt stays within image generation service limits.

The `[SAME]` token allows scenes to inherit unchanged field values from the previous scene without repeating them, further reducing output size.

Scene action fields must never start with the character subject (that is provided by char_base) and must never repeat location-defined props (those are already in the location string). This "field responsibility" separation prevents redundant text that pushes assembled prompts over budget.
