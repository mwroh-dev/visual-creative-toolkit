# script-pipeline

**Purpose:** Three-stage script validation pipeline: generator produces raw dialogue scripts, middleware applies deterministic rule-based fixes, validator performs semantic cross-episode consistency checks with auto-fix and regeneration triggers.

**Dependencies:**
- Claude agent framework (Read, Write, Bash tools)
- Input from upstream topic/design stage: `episode_design.json`, `episode_characters.json`

**Inputs:**
- `{episode_dir}/1-design/episode_design.json` — episode structure (theme, 10 micro-situations, relationship context)
- `{episode_dir}/2-script/episode_characters.json` — character definitions (A and B speakers)
- `{episode_dir}/2-script/shot_list.json` — shot list (required by consistency-validator)

**Outputs:**
- `{episode_dir}/2-script/script.json` — dialogue script (generator output)
- `{episode_dir}/2-script/image_prompts.json` — image prompts (after middleware + validator pass)
- `{episode_dir}/2-script/middleware_report.json` — word substitution log
- `{episode_dir}/2-script/validation_report.json` — consistency check results

**How it connects:**
- Upstream: topic design stage (produces episode_design.json, episode_characters.json)
- Downstream: `visual-prompter` module reads image_prompts.json; `video-producer` module reads script.json for TTS

**Key design decision:** The three stages have deliberately different responsibilities and correction authorities.

Stage 1 (generator) is a creative LLM agent — it produces content but makes mistakes.
Stage 2 (middleware) applies a deterministic word substitution table without semantic judgment: `walking → standing`, `laughing → smiling warmly`, etc. It never decides whether a substitution is appropriate — it always substitutes. This avoids LLM hallucination in the correction step.
Stage 3 (validator) applies semantic cross-episode consistency checks: character appearance continuity, location consistency within situations, lens tag normalization. It auto-fixes MINOR violations and triggers regeneration for CRITICAL violations (character position swap, invalid shot_type). The regeneration loop is capped at 2 attempts — after which `manual_review_required: true` is set. This prevents infinite loops while still catching structural errors automatically.

The separation exists because deterministic rules (middleware) must never be subject to LLM judgment variance, while semantic consistency (validator) requires context-aware comparison that only an LLM can perform.
