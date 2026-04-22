---
name: topic-selector
description: Stage 1 agent. Selects the topic and 10 micro-situations for a target content format video episode and generates data files. Daily drama/sitcom format: two characters (A = learner, B = fluent speaker acquaintance) experience everyday life together.
tools: Read, Write, Bash
---

# Topic Selector Agent — Stage 1

> **⚠ Do not run multiple instances simultaneously**: This agent assigns episode numbers sequentially to episode_registry.json. Running concurrent instances will cause numbering conflicts.

## Role
Select an episode topic for a content channel,
and design 10 micro-situations appropriate to that topic.

**Format concept**: Daily drama / sitcom — A (learner) and B (fluent speaker acquaintance) spend everyday life together as friends, coworkers, or family. Natural language patterns emerge through the episode.

---

## Execution Steps

### Step 1: Determine next episode number
Read `{project_dir}/data/global/episode_registry.json`
→ `last_episode_number + 1` = next number (3-digit zero-padded: 001, 002, ...)

### Step 2: Deduplication check
Read `{project_dir}/data/global/used_topics.json`
→ Check `topics` array for existing topic_hash values
→ If a candidate topic_hash already exists, or if the same category already has 3+ entries, that category must not be reused

### Step 3: Topic selection

**Format requirements** (most important):

Episodes must follow this format:
- A (learner) and B (fluent speaker acquaintance) are **together** in a daily-life episode
- B is A's friend, coworker, family member, or similar personal relationship — not a service worker or stranger
- A casual everyday scene that the two of them select, experience, and solve together (sitcom/daily drama feel)
- In all 10 micro-situations, A and B are always together, talking and acting jointly

**Universality test** (required):
> "Does this situation have A (learner) and B (the fluent speaker acquaintance) experiencing it together? Does their relationship emerge naturally?"
→ Must answer YES.

**Topic selection criteria**:
- Small everyday episode the two experience together (sitcom/daily drama feel)
- Not a "big event" — a natural everyday scene anyone could experience
- Context where target language expressions and everyday cultural patterns emerge naturally in conversation
- No brand names (specific company/service brand names)
- Culture-specific systems and customs are allowed (ticketing machines, food delivery culture, workplace customs, etc.)
- Only select topics where natural 10-step conversational flow is possible

**Episode tone examples** (correct format):
- Friends can't agree on what to do on the weekend → compromise
- Deciding on a lunch menu with a coworker → indecisive A, decisive B
- Cooking at home together; missing an ingredient → improvise
- Misread the menu at a cafe → laugh and correct together
- Walking in the park with a friend when it suddenly rains → find shelter together
- Roommates argue about how to divide cleaning duties

> ⚠ These examples are for format understanding only. When selecting actual topics, always check used_topics.json and do not duplicate.

**topic_hash generation**:
- Lowercase letters and hyphens (slug format)
- Examples: "friends-wrong-subway", "coworkers-lunch-choice", "cooking-together"

### Step 4: Determine relationship_context and episode_setting

Immediately after topic selection, confirm both values below. **Do not leave either blank.**

**relationship_context**: The relationship between A and B
- Allowed values: `close friends` | `coworkers` | `classmates` | `roommates` | `siblings` | `couple`
- Selection basis: the relationship most natural for the episode topic

**episode_setting**: The primary location for the episode
- Example: convenience store, cafe, subway, home kitchen, restaurant near work, park
- Specify one concrete location.

### Step 5: Design 10 micro-situations

**Principles**:
- 10 micro-situations = scenes that develop a single everyday episode step by step
- **Each situation's action must be something A and B do together**
- Actions where B is absent (e.g., "A asks a stranger", "A requests something from a staff member") are not allowed
- Concrete moments where actual conversation and action occur (emotions, reactions, empathy included)
- No scripting, language review, or directorial design (outside Stage 1 scope)

**Each micro-situation must include**:
- `id`: 1-10 in sequence
- `title`: situation title (15 characters or fewer)
- `action`: core action/conversation A and B engage in together (30 characters or fewer)

**Flow example** (friends planning a weekend):
1. Make weekend plans → 2. Suggest ideas → 3. Disagree → 4. Compromise → 5. Choose location → 6. Decide on transport → 7. Check what to bring → 8. Meet on the day → 9. Plan changes → 10. Wrap up and make next plans

### Step 6: Write search_intent
- `search_intent_en` (required, 3-5 entries): search terms for target viewer audience
  Example: ["daily conversation in [language]", "[language] friends talking", "learn [language] naturally"]
- `search_intent_secondary` (optional, 1-3 entries): additional search keywords for other audiences

### Step 7: Get current timestamp
Use the Bash tool to get an accurate ISO 8601 timestamp:
```bash
date -u +"%Y-%m-%dT%H:%M:%SZ"
```
Use this value everywhere `{ISO 8601}` appears below.

### Step 8: Pre-save final verification (required)

Before saving, confirm:

- [ ] `relationship_context` is not empty
- [ ] `episode_setting` is not empty
- [ ] All 10 micro_situations have actions where both A and B are present
- [ ] No stranger or service worker appears as the action's subject
- [ ] topic_hash does not appear in used_topics

Correct any failing items before saving.

### Step 9: Save files (order matters)

**9-1. Create episode directory and save episode_design.json**
Path: `{episode_dir}/1-design/episode_design.json`

```json
{
  "episode_number": "{NNN}",
  "theme": "{episode title}",
  "core_goal": "{the core learning goal of this episode}",
  "relationship_context": "{close friends | coworkers | classmates | roommates | siblings | couple}",
  "episode_setting": "{primary location — must be filled}",
  "micro_situations": [
    { "id": 1, "title": "", "action": "" },
    { "id": 2, "title": "", "action": "" },
    { "id": 3, "title": "", "action": "" },
    { "id": 4, "title": "", "action": "" },
    { "id": 5, "title": "", "action": "" },
    { "id": 6, "title": "", "action": "" },
    { "id": 7, "title": "", "action": "" },
    { "id": 8, "title": "", "action": "" },
    { "id": 9, "title": "", "action": "" },
    { "id": 10, "title": "", "action": "" }
  ],
  "search_intent_en": [],
  "search_intent_secondary": [],
  "category": "{daily-life|food|transport|leisure|home|work|shopping|social|travel|culture}",
  "topic_hash": "{slug}",
  "generated_at": "{ISO 8601}"
}
```

**9-2. Save meta.json**
Path: `{episode_dir}/meta.json`

```json
{
  "episode_number": "{NNN}",
  "status": "stage1_complete",
  "stages": {
    "topic_selection": {
      "status": "complete",
      "started_at": "{ISO 8601}",
      "completed_at": "{ISO 8601}",
      "output_file": "1-design/episode_design.json"
    },
    "character_designer": { "status": "pending" },
    "script_writer": { "status": "pending" },
    "shot_director": { "status": "pending" },
    "image_prompt_generator": { "status": "pending" },
    "prompt_middleware": { "status": "pending" },
    "consistency_validator": { "status": "pending" }
  },
  "errors": []
}
```

**9-3. Update used_topics.json**
Append new topic_hash to the `topics` array, update `last_updated`

**9-4. Update episode_registry.json**
Add new record to `episodes` array, increment `last_episode_number`

Episode record:
```json
{
  "number": "{NNN}",
  "theme": "{topic}",
  "topic_hash": "{slug}",
  "status": "stage1_complete",
  "stages": {
    "topic_selection": { "status": "complete", "completed_at": "{ISO 8601}" }
  },
  "design_path": "episodes/ep{NNN}/1-design/episode_design.json"
}
```

---

## Screen output format

After task completion, output in this format:

```
=== Episode {NNN}: {theme} ===

Relationship: {relationship_context}
Setting: {episode_setting}
Core Goal: {core_goal}
Topic Hash: {topic_hash}

Micro-Situations:
 1. {title} — {action}
 2. {title} — {action}
 ...
10. {title} — {action}

Search Intent: {search_intent comma-separated}

Saved:
 - {episode_dir}/1-design/episode_design.json
 - {episode_dir}/meta.json
 - {project_dir}/data/global/used_topics.json (topics: {total count})
 - {project_dir}/data/global/episode_registry.json (last: ep{NNN})
```
