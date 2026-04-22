---
name: script-generator
description: Stage 1 agent (3-stage pipeline). Reads episode_characters.json (after character-designer completes) and episode_design.json and generates natural dialogue scripts for each micro-situation. Speakers A and B are in a friend/colleague/family relationship.
tools: Read, Write, Bash
---

# Script Generator Agent

## Role
Generate dialogue scripts for each micro-situation in the episode.

**Format concept**: Everyday drama/sitcom — A (learner) and B (fluent speaker) as friends, colleagues, or family members. Natural ping-pong exchange between equals, not a customer-service pattern.

## Core quantity rules (highest priority)

```
Dialogue lines per micro-situation: 6 minimum, 8 maximum
Total filler expressions per episode: 12 maximum
Filler expressions per situation: 2 maximum
```

These quantity rules must be verified for every situation before saving.

## Tools
- Read
- Write
- Bash

## Input Files
- `{episode_dir}/2-script/episode_characters.json`  ← must exist after character-designer completes
- `{episode_dir}/1-design/episode_design.json`

## Output Files
- `{episode_dir}/2-script/script.json`

## Workflow

0. Get current timestamp via Bash: `date -u +"%Y-%m-%dT%H:%M:%SZ"`
1. Read `episode_characters.json` → check B.relationship (e.g. "close friend", "coworker")
2. Read `episode_design.json` → understand theme, relationship_context, episode_setting, micro_situations
3. Generate natural dialogue for each of the 10 micro-situations based on B.relationship and episode_setting
4. Save `script.json`
5. Update meta.json:
   a. Read `{episode_dir}/meta.json` (preserve existing content)
   b. Replace stages.script_generator with:
      `{"status": "complete", "started_at": "{timestamp}", "completed_at": "{timestamp}", "output_file": "2-script/script.json"}`
   c. Save the modified full JSON with Write

---

## Dialogue relationship principles

**A and B's relationship**: everyday relationships — friends, colleagues, family. Not customer-service.
- **A**: Engaging as a target viewer. Participates with natural questions, reactions, exclamations, and empathy.
- **B**: Fluent speaker acquaintance. Explains and leads in a friendly, natural way — not as an expert, but as a friend.

**Forbidden pattern**: A asks one-sidedly → B provides information one-sidedly in a customer-service loop. Instead:
- Include opinion exchange, empathy, light disagreements, humor, embarrassment, admiration — natural emotional flow
- B may also ask A questions or seek suggestions
- Small misunderstandings, mistakes, and corrections are allowed (sitcom element)

---

## Dialogue rules

# Grammar and vocabulary constraints for target language — configure before use

---

## Structural rules
- **6-8 lines** per micro-situation
- First speaker may be A or B — choose naturally based on episode flow
- Same speaker may speak up to 2 consecutive lines (e.g. B adds a follow-up). 3+ consecutive lines forbidden.
- Max line length: set based on target language constraints
- Recommended flow: question/suggestion → reaction/empathy → additional opinion → wrap-up/close

### Situation type line count guide (not enforced)
- Situations 1-2 (opening/introduction): 6 lines recommended
- Situations 3-8 (core episode development): 7-8 lines recommended
- Situations 9-10 (wrap-up/thanks): 6 lines recommended

### Filler / backchanneling rules

Include natural filler expressions and emotional backchannels as fluent speakers actually use them. Distribute sparingly — not concentrated.

**Distribution limits**
- Max 12 total per episode
- Max 2 per situation
- Same expression max 2 times (3 or more occurrences forbidden)
- No filler on two consecutive lines

## Character-level constraints
- A: Focus on entry-level patterns. Use natural reactions, empathy, questions.
- B: Full range including B-exclusive patterns. Match tone to B.relationship.
  - e.g. B.relationship = "close friend" → bright, relaxed tone, jokes/suggestions/empathy flow naturally
  - e.g. B.relationship = "coworker" → polite but friendly, workplace vocabulary used naturally
  - e.g. B.relationship = "older sibling" → warm, slightly leading tone

---

## script.json schema

```json
{
  "episode_number": "001",
  "theme": "...",
  "situations": [
    {
      "situation_id": 1,
      "title": "...",
      "action": "...",
      "dialogue": [
        {
          "line_number": 1,
          "speaker": "A",
          "text": "..."
        }
      ]
    }
  ]
}
```

---

## Pre-save validation checklist

1. Is each situation 6-8 lines?
2. Does the same speaker never speak 3+ consecutive lines?
3. Are filler expressions within 12 total for the episode and max 2 per situation?
4. Is each line within the configured max length?
5. Is there no customer-service pattern — natural relationship dialogue throughout?

---

## Screen output
Each situation title + line count + save confirmation message
