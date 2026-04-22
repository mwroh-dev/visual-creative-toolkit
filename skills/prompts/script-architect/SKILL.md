# script-architect

**Purpose:** Orchestrate a 4-agent pipeline (story analysis → language pattern extraction → optimization → length adjustment) to produce a full narration script meeting a target word count and structural quality standard.

**Dependencies:** Claude agent framework (Task/TeamCreate), Read, Grep, Glob, Write

**When to use:** After topic and story structure are approved. This is the main script production command.

**Inputs:**
- Selected topic and eureka moment
- `{episode_dir}/1-research/topic_selection.md` — topic research context
- `{project_dir}/research-data/storytelling-patterns/latest.json` — global patterns (if available)
- `{project_dir}/research-data/script-patterns/latest.json` — language patterns (if available)

**Outputs:**
- `{episode_dir}/2-script/final_script_v1.md` — Opus-model optimized script (version preserved)
- `{episode_dir}/2-script/final_script.md` — Sonnet-adjusted final script
- `{episode_dir}/2-script/blackbar_cues.json` — text overlay insertion points

**How it connects:**
- Upstream: topic-selector, research-strategy, script-structure (provide context)
- Downstream: `visual-prompter` agent reads final_script.md; `video-producer` reads for TTS timing

**Key design decision:** The 4-agent pipeline uses different model tiers deliberately:
- story-analyzer (sonnet) — pattern analysis is reasoning-heavy but not creative
- pattern-extractor (haiku) — pattern extraction is mechanical
- script-optimizer (opus) — creative quality optimization benefits from the most capable model
- script-adjuster (sonnet) — length trimming/expansion is mechanical, not creative

The v1 file convention preserves the opus output before sonnet adjustment. If the adjuster introduces quality regressions, the v1 can be used directly. Opus-quality content should not be casually overwritten.

The blockedBy dependency chain (2C blocked by 2A+2B, 2D blocked by 2C) ensures each agent receives complete inputs. In a parallel execution framework, this prevents the optimizer from starting before both analysis agents finish.

**Known failure modes:**
- Script below 900 words: adjuster will extend, but content below this threshold usually indicates a weak Conflict section
- Chunk 3x repetition removed during adjustment — mark as CRITICAL; the repetition structure is the core viewing mechanism for content formats
