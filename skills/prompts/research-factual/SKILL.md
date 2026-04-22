# research-factual

**Purpose:** Discover high-performing story structures for factual/viral content using a multi-round ReAct loop — generating query hypotheses, running video platform searches, evaluating evidence, and refining until strong story types are confirmed with data.

**Dependencies:** `platform_search.py` (Video Platform API wrapper)

**When to use:** When you need to identify which story formats ([topic angle], [topic type], failure-reversal, etc.) have demonstrated audience demand — before committing to a specific topic.

**Inputs:**
- `budget_units` — controls search depth (500/1000/3000/9000)
- `{project_dir}/research-data/story-trends/latest.json` — previous run context (dead angles, winning types)

**Outputs:**
- `{project_dir}/research-data/story-trends/report_YYYYMMDD.json` — full round-by-round evidence
- `{project_dir}/research-data/story-trends/latest.json` — updated cumulative context

**How it connects:**
- Upstream: none (pure research)
- Downstream: `topic-selector` prompt uses winning_story_types to score candidates; `research-isolated` agent uses this as one of three isolated research streams

**Key design decision:** Round 1 (R1) queries must describe story *structure* and *emotional arc* — never specific subject names. If R1 queries name specific subjects, the agent is searching for content it already knows exists, not discovering what structures perform well. Structural queries ("child forgot something outside overnight impactful [topic]") find videos across many subjects and reveal which emotional patterns drive views.

Round 2 (R2) queries are always single-subject refinements of R1 winners — never multi-subject compound queries. Compound queries return near-zero results and appear to show low demand for topics that actually have strong individual demand.

**Known failure modes:**
- `recent_count == 0` with large `total_results_approx` indicates an old niche — not eliminated but flagged as potentially saturated
- R1 winner with `max_channel_subs > 1,000,000` indicates a winner-takes-all market — high risk entry
