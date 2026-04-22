# script-localization

**Purpose:** Adjust a completed script to meet a target word count and duration by selectively expanding high-interest sections (Conflict, Eureka) or contracting low-interest sections (Outro, Setup), while preserving narrator voice, vocabulary level, and structural key phrases.

**Dependencies:** Read, Grep, Glob, Write

**When to use:** After `script-architect` produces a first draft that is outside the target word count range.

**Inputs:**
- `{episode_dir}/2-script/final_script_v1.md` — source script (version 1, never modified)
- `{episode_dir}/2-script/blackbar_cues_v1.json` — text overlay cues (version 1)
- `{target_word_count}` — e.g., 1000-1080 for a 9-minute episode at 120 words/minute

**Outputs:**
- `{episode_dir}/2-script/final_script.md` — adjusted script (new file, v1 preserved)
- `{episode_dir}/2-script/blackbar_cues.json` — updated cues if scene IDs shifted

**How it connects:**
- Upstream: `script-architect` (produces v1 script)
- Downstream: `visual-prompter`, `video-producer`

**Key design decision:** The agent rates each section by interest level before deciding where to expand or contract:
- Conflict / Eureka sections (rating 5): highest expansion priority
- Resolution section (rating 4): medium expansion priority
- Setup section (rating 3): medium contraction priority
- Outro section (rating 2): highest contraction priority

This prevents "padding" (adding uninteresting filler to reach word count) which reduces audience retention. Expansion always targets the most engaging sections.

The v1 file is never modified. This preserves model-quality output as a rollback point.

**Known failure modes:**
- Expanding Outro past 120 words → CTA becomes too long, algorithm retention penalty
- Removing 3x key phrase repetition during contraction → breaks learning structure for content-format formats; mark as CRITICAL and preserve
