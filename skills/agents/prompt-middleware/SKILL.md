# prompt-middleware

**Purpose:** Apply a deterministic word substitution table to raw image prompts, flagging structural schema errors and invalid shot types for downstream handling by the consistency validator.

**Dependencies:**
- Claude agent framework (Read, Write, Bash tools)

**Inputs:**
- `{episode_dir}/2-script/image_prompts.json` — raw prompts from image-prompt-generator

**Outputs:**
- `{episode_dir}/2-script/image_prompts.json` — overwritten with substitutions applied
- `{episode_dir}/2-script/middleware_report.json` — substitution log with status

**How it connects:**
- Upstream: image-prompt-generator (produces raw image_prompts.json)
- Downstream: consistency-validator (reads middleware_report.json to know which items were BLOCKED)

**Key design decision:** This agent applies substitutions **without semantic judgment**. Every occurrence of a banned word is replaced, regardless of context. The word boundary rule prevents false positives (e.g., "sleepwalking" is not replaced by the "walking" rule). This deterministic behavior is intentional — if the rule were applied with LLM judgment ("is this use of 'walking' problematic?"), results would vary between runs. Consistency in a production pipeline requires that the same input always produces the same output.

BLOCKED items (schema errors, invalid shot_type) are flagged but not corrected — the consistency-validator handles those with semantic context. The middleware never modifies what it cannot fix deterministically.

The `scan_confidence: "best-effort"` field in the report is honest: LLM-executed string matching may miss edge cases (unusual capitalization, Unicode lookalikes). The consistency-validator re-runs the same substitution table as a safety net (check M5).
