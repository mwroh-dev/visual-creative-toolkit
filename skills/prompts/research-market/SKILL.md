# research-market

**Purpose:** Analyze competitor video channels by collecting real transcripts and metadata, then extract hook patterns, word usage, topic angles, and success factors through a 4-phase structured analysis.

**Dependencies:** WebSearch, WebFetch, Bash (transcript API Python package), Read, Write

**When to use:** Before launching a new content series or when a channel's growth has plateaued — use this to map the competitive landscape and identify differentiated angles.

**Inputs:**
- Channel name or URL to analyze
- Optional: number of videos to analyze (default 5, ideal 10)

**Outputs:**
- `output/channel-analysis/{channel-name}-analysis.md` — full analysis report with hook patterns, word frequency, topic angles, structure patterns, and actionable insights

**How it connects:**
- Upstream: none (entry point for market research)
- Downstream: feeds into research-strategy (angle selection) and topic-selector (topic scoring)

**Key design decision:** The agent extracts actual transcripts before making any pattern claims. Analysis without transcripts is speculation — title/description patterns can mislead because high-view videos may succeed despite their titles, not because of them. The 4-phase sequence (discover → metadata → transcript → analyze) enforces evidence collection before conclusion formation.

**Known failure modes:**
- Channels with auto-generated captions only: transcript quality varies, patterns may reflect ASR errors
- Channels under 10 videos: sample too small for reliable pattern extraction, explicitly flagged
- Channels that block transcript API: fallback to metadata-only analysis with reduced confidence
