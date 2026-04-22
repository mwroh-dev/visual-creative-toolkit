# content-gen-dialogue

**Purpose:** Generate 10-situation dialogue scripts for a two-character target content format episode, using an A-A-B-B turn pattern within 6-8 lines per situation, maintaining natural relationship dynamics rather than customer-service interaction patterns.

**Dependencies:** Read, Write, Bash

**When to use:** After character and episode design are confirmed.

**Inputs:**
- `{episode_dir}/2-script/episode_characters.json` — character definitions (A: learner, B: fluent speaker, their relationship)
- `{episode_dir}/1-design/episode_design.json` — episode theme, 10 micro-situations

**Outputs:**
- `{episode_dir}/2-script/script.json` — dialogue script with per-line speaker attribution

**How it connects:**
- Upstream: topic-selector (produces episode_design.json), character-designer (produces episode_characters.json)
- Downstream: `shot-director` prompt (uses script.json to determine camera angles), `video-producer` module (TTS generation input)

**Key design decision:** The 6-8 lines per situation constraint maps to the clip count expected from the downstream shot director (2 shots per situation × 10 situations = 20 shots). Fewer lines produce under-populated situations; more lines exceed the visual budget.

The anti-customer-service rule requires opinion exchange, mild disagreement, humor, surprise, and B asking A questions — not just Q&A patterns. These dynamics make dialogue content engaging and realistic. Each situation should model a different conversational move (suggesting, declining, agreeing, correcting, expressing surprise, etc.).

Grammar and vocabulary rules in this prompt are placeholders that must be replaced with your target language's level-appropriate constraints before use.

**Known failure modes:**
- More than 2 consecutive lines from the same speaker — breaks A-A-B-B pattern and reduces dialogue naturalness
- Lines exceeding target character count — downstream TTS clip duration may exceed video editor clip length
