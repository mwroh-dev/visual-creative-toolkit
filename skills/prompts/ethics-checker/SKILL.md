# ethics-checker

**Purpose:** Review research content for a given topic against platform content guidelines across 5 risk categories, producing a content guideline document with banned expressions, safe alternatives, and image prompt restrictions for the downstream script and visual pipeline.

**Dependencies:** Read, Write, WebSearch

**When to use:** After research is complete, before script writing begins. The output is mandatory input for both the script agent and the visual director agent.

**Inputs:**
- Topic name
- `{episode_dir}/1-research/research.md` — topic research content

**Outputs:**
- `{episode_dir}/1-research/ethics-guide.md` — content guideline with risk areas, banned expressions, safe alternatives, image prompt restrictions

**How it connects:**
- Upstream: topic research (provides research.md)
- Downstream: `script-structure` and `visual-prompter` both require ethics-guide.md as mandatory input before execution

**Key design decision:** The 5-category framework covers the most common demonetization and age-restriction triggers for educational channels: (1) suggestive content, (2) violence, (3) hate speech, (4) dangerous behavior demonstration, (5) image generation risk. The image generation risk category exists because a script phrase that is textually benign ("she took off her coat") can produce unsafe AI image outputs — the ethics checker catches these mismatches before they reach the visual director.

The redirect strategy for each category provides concrete alternatives, not just prohibitions. "Show surrounding objects, not the person" is actionable; "avoid suggestive content" is not.

**Known failure modes:**
- Ethics guide not read by visual director → image prompts may contain policy-violating content
- Over-blocking ordinary daily activities → causes unnecessary redirect shots that break narrative continuity
