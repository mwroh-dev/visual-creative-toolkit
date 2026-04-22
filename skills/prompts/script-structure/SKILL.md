# script-structure

**Purpose:** Design episode story architecture before any narration is written — proposing 3 story angles scored on relatability/causality/learning-value, then expanding the approved angle into a scene-by-scene blueprint with emotion arc, sensory cues, and vocabulary targets.

**Dependencies:** Read, Write

**When to use:** Between topic selection and full script writing. This agent gates script production — the script writer should never start without an approved blueprint.

**Inputs:**
- Topic name
- `{episode_dir}/1-research/research.md` — topic background research
- `{episode_dir}/1-research/ethics-guide.md` — content restrictions
- `{project_dir}/persona.md` — narrator persona definition (user must create)

**Outputs:**
- Phase A: `{episode_dir}/2-script/story-angles.md` — 3 angle proposals with scoring
- Phase B: `{episode_dir}/2-script/storyline.md` — approved angle expanded to full scene breakdown (8-12 scenes, 100-110 lines total)

**How it connects:**
- Upstream: topic-selector (provides topic), research-factual / ethics-checker (provide context)
- Downstream: `script-architect` expands storyline.md into full narration

**Key design decision:** The agent runs in two phases — it never writes a storyline without an approved angle. Phase A ends immediately after writing story-angles.md. The user (or orchestrator) reads story-angles.md, appends an `[APPROVED]` marker to the chosen angle, then triggers Phase B. This gate prevents wasted work on an angle the creator doesn't want.

Each scene in the storyline specifies sensory cues (visual / auditory / tactile / olfactory / gustatory) because downstream image prompts need sensory richness to produce engaging visuals.

**Known failure modes:**
- Phase B triggered without [APPROVED] marker in story-angles.md — agent must check for this explicitly before proceeding
- Storyline scenes with no sensory cues produce flat visual prompts downstream
