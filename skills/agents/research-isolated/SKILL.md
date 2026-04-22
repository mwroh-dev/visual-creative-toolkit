# research-isolated

**Purpose:** Run 3 parallel research agents in fully isolated contexts, then aggregate results through a judge agent to select top topic candidates with evidence-backed scoring.

**Dependencies:**
- Claude agent framework (Task/TeamCreate/SendMessage tools)
- `platform_search.py` — Video Platform API wrapper
- `channel_discover.py` — channel discovery tool
- `transcript_fetch.py` — video platform transcript fetcher
- `vocab_db_update.py` — pattern database updater
- `merge_channel_intel.py` — channel intel merge utility

**Inputs:**
- `episode` — episode identifier (e.g., `ep1`)
- `category` — content category string for this research run
- `budget_units` — integer controlling search depth (500 / 1000 / 3000 / 9000)
- `{project_dir}/research-data/` — cumulative research data directory (created on first run)

**Outputs:**
- `{project_dir}/{episode}/1-research/topic_selection.md` — human-readable top-3 topic candidates with scores
- `{project_dir}/research-data/topic-selections/ep{N}_YYYYMMDD.json` — structured selection data
- `{project_dir}/research-data/story-trends/latest.json` — updated story research data
- `{project_dir}/research-data/content-format/latest.json` — updated format/language patterns
- `{project_dir}/research-data/channel-intel/latest.json` — updated channel competitive data

**How it connects:**
- Upstream: none (this is the pipeline entry point)
- Downstream: `script-pipeline` module consumes `topic_selection.md` to determine the episode topic

**Key design decision:** The 3 research agents run in **separate Claude Task contexts** within a single orchestrator message. This is not just parallelism — it is enforced context isolation. Each agent is permitted to access only its own data partition (story-trends / content-format / channel-intel). The judge sees all three results but cannot call search tools itself. This prevents the most common failure mode: an agent that reads another agent's conclusions will produce correlated (not independent) analysis, defeating the purpose of running three agents.

The `budget_units` parameter gates the number of video platform API calls each agent can make. At `budget_units=1000` (test mode), each agent performs minimal searches; at `9000` (production), full depth. This allows cost-controlled development runs with the same agent code.
