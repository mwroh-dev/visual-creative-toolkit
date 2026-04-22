# topic-selector

**Purpose:** Score and select episode topics using a 6-criteria formula (need intensity × location appeal × interaction density × resolution clarity × thumbnail potential × cultural specificity), preventing duplicates across the episode archive.

**Dependencies:** Read, Write, Bash, WebSearch (for trend research)

**When to use:** At the start of each new episode production cycle.

**Inputs:**
- `{project_dir}/data/global/used_topics.json` — archive of previously used topic hashes
- `{project_dir}/data/global/episode_registry.json` — episode number registry

**Outputs:**
- `{episode_dir}/1-design/episode_design.json` — episode theme, relationship context, setting, 10 micro-situations
- `{project_dir}/data/global/used_topics.json` — updated with new topic hash
- `{project_dir}/data/global/episode_registry.json` — updated with new episode number

**How it connects:**
- Upstream: none (entry point)
- Downstream: `script-pipeline` (consumes episode_design.json), `shot-director` prompt (consumes micro-situations)

**Key design decision:** Two variants exist for different content formats:

`prompt-single-narrator.md` — for single-character monologue content (travel vlogs, daily routine narration, cultural commentary). Uses the episode formula: clear need → external location → person interaction → resolution.

`prompt-dialogue.md` — for two-character dialogue content (target content format, sitcom-style episodes). Enforces `relationship_context` (close friends / coworkers / roommates etc.) and requires that all 10 micro-situations involve BOTH characters acting together.

**Known failure modes:**
- Topics that work in monologue format often fail in dialogue format (solo activities score low on interaction density)
- Brand name references in episode designs leak into downstream script and image prompts — catch at this stage
