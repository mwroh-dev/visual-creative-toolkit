# research-strategy

**Purpose:** Analyze a confirmed topic from multiple story angles, score each on relatability, causal clarity, and learning value, then produce a structured 6-section script draft (Hook → Setup → Conflict → Eureka → Resolution → Outro) using the highest-scoring angle.

**Dependencies:** Read, Glob, WebSearch (optional), Write

**When to use:** After a topic has been selected, before writing the full script. Produces the story architecture that `script-architect` will expand.

**Inputs:**
- Selected topic name and eureka moment description
- `{project_dir}/research-data/storytelling-patterns/latest.json` — global pattern database
- Optional: `{project_dir}/channel-samples/*/video_data.json` — competitor channel data

**Outputs:**
- `{episode_dir}/2-script/script_draft_raw.md` — structured 6-scene story draft with narration targets and visual notes
- `{project_dir}/research-data/storytelling-patterns/latest.json` — updated with newly confirmed patterns

**How it connects:**
- Upstream: topic selection (provides confirmed topic)
- Downstream: `script-architect` prompt expands the draft into full narration

**Key design decision:** The global storytelling patterns database (`storytelling-patterns/latest.json`) accumulates across episodes. If the database has 3+ winning hook patterns and a 9-minute episode template, the agent skips re-analyzing competitor channels and goes directly to draft creation. This "Tier 0" shortcut reduces cost and latency for recurring production runs while preserving the initial analysis investment.

The 6-section template (Hook 0-30s / Setup 30s-2m / Conflict 2m-4m30s / Eureka 4m30s-6m / Resolution 6m-8m / Outro 8m-9m) with word count targets per section provides enough structure for the downstream script writer to hit the total word count target without needing to recount after writing.

**Known failure modes:**
- Over-reliance on small channel sample without transcript data — patterns are title/description inferences; mark results with `data_source: "sample_limited"`
