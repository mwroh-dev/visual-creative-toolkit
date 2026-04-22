# content-gen-topic

**Purpose:** Design the structural blueprint for a two-character sitcom-format dialogue episode: select a daily-life topic, define the A/B speaker relationship, and create 10 micro-situations that form a coherent episode arc with both characters present throughout.

**Dependencies:** Read, Write, Bash

**When to use:** At the start of each new dialogue episode.

**Inputs:**
- `{project_dir}/data/global/used_topics.json` — previously used topic hashes (deduplication)
- `{project_dir}/data/global/episode_registry.json` — episode number sequence

**Outputs:**
- `{episode_dir}/1-design/episode_design.json` — episode structure with 10 micro-situations

**How it connects:**
- Upstream: none
- Downstream: `content-gen-dialogue` (uses micro-situations as scene prompts), `shot-director` (uses relationship_context for camera angle rules)

**Key design decision:** The `relationship_context` field (close friends / coworkers / classmates / roommates / siblings / couple) determines the register (formal vs casual), power dynamics, and plausible conflict types. A close-friends episode allows playful bickering; coworkers should use formal language; siblings can be more direct. The downstream script writer uses this context to select appropriate expressions.

Each of the 10 micro-situations must have both A and B present and acting together. Situations where one character interacts with a stranger while the other is absent violate the format.

**Known failure modes:**
- "Large event" topics (concerts, festivals) create situations where A and B get separated — reject these
- Topics set entirely indoors lack visual variety needed for image generation downstream
