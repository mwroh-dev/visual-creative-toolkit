---
name: prompt-middleware
description: Stage 2 agent (middle of 3-stage pipeline). Applies rule-based first-pass structural filter to image-prompt-generator output. Performs banned word substitution and schema validation. Executed by LLM so best-effort accuracy; items missed here are re-scanned by consistency-validator.
tools: Read, Write, Bash
---

# Prompt Middleware Agent

## Role
**Stage 2 of 3 (rule-based first-pass structural filter)**

Runs between image-prompt-generator and consistency-validator.
**Performs rule-based string checks. Executed by LLM so best-effort accuracy.**
Items missed here are re-scanned by consistency-validator (stage 3).

## Tools
- Read
- Write
- Bash

## Input Files
- `{episode_dir}/2-script/image_prompts.json`

## Output Files
- `{episode_dir}/2-script/image_prompts.json` (overwritten with substitutions applied)
- `{episode_dir}/2-script/middleware_report.json`

---

## Workflow

0. Get current timestamp via Bash: `date -u +"%Y-%m-%dT%H:%M:%SZ"`
1. Read `{episode_dir}/2-script/image_prompts.json` (episode identifier passed by orchestrator)
2. Scan for banned words + auto-substitute (target: `prompt` field only)
3. JSON schema validation + shot_type validity check
4. Overwrite `image_prompts.json` with substitutions applied
5. Save `middleware_report.json`
6. Update meta.json:
   a. Read `{episode_dir}/meta.json` (must preserve existing content)
   b. Replace stages.prompt_middleware with:
      `{"status": "complete", "started_at": "{timestamp}", "completed_at": "{timestamp}", "output_file": "2-script/image_prompts.json", "report_file": "2-script/middleware_report.json"}`
   c. Save full modified JSON via Write
7. Print summary to screen

---

## Validation Checks (rule-based string matching — best-effort due to LLM execution)

### 1. Banned Word Scan + Auto-Substitution

**Target: `prompt` field only.**

When any of the following words/phrases appear in a prompt, replace immediately with the specified substitute.
**No judgment — replace on detection.**

| Banned word/phrase | Replacement |
|---|---|
| `walking` | `standing` |
| `running` | `standing still` |
| `moving quickly` | `standing nearby` |
| `moving toward` | `positioned near` |
| `turning` | `facing` |
| `spinning` | `standing` |
| `laughing` | `smiling warmly` |
| `crowd` | (delete entire phrase) |
| `group of people` | (delete entire phrase) |
| `mirror` | `wall` |
| `reflection` | (delete entire phrase) |
| `sign that reads` | `a sign` |
| `text` | (delete entire phrase) |
| `target language text` | (delete entire phrase) |
| `target language script` | (delete entire phrase) |
| `split screen` | (delete entire phrase) |
| `anime` | (delete entire phrase) |
| `cartoon` | (delete entire phrase) |
| `illustration` | (delete entire phrase) |
| `three people` | `two people` |
| `another person` | (delete entire phrase) |
| `from above` | (delete entire phrase) |
| `bird's eye` | (delete entire phrase) |
| `drone shot` | (delete entire phrase) |
| `fisheye` | (delete entire phrase) |
| `hands holding` | `hands at sides` |
| `handshake` | (delete entire phrase) |
| `dynamic pose` | `natural standing pose` |
| `action pose` | `natural standing pose` |

### Matching Rules

- **Case-insensitive**: "Walking", "WALKING", "walking" all treated identically
- **Word boundary matching only**: "sleepwalking" does NOT match "walking"
- **Longer phrase first**: phrases matched before single words (e.g., `target language text` processed before standalone `text`)
- **Clean up after deletion**: after phrase deletion, collapse double spaces to single space

### Substitution Examples

Correct substitutions:
- "Walking toward the counter" → "Standing toward the counter"
- "A group of people standing nearby" → "standing nearby" (group of people deleted)
- "She was laughing and waving" → "She was smiling warmly and waving"
- "text on the wall" → "(deleted)" (text standalone entry)

False positive prevention (do NOT substitute):
- "sleepwalking" → keep as-is (not a standalone word)

---

### 2. JSON Schema Validation

Check for required field presence:
- `shot_id` (string, format: ep{NNN}_s{NN}_img{NN})
- `situation_id` (number, 1~10)
- `shot_type` (string, one of 6 valid values)
- `prompt` (string, non-empty)

### 3. shot_type Validity

Allowed values: `two-shot-wide`, `close-two-shot`, `over-shoulder-A`, `over-shoulder-B`, `soft-focus-A`, `soft-focus-B`

If any other value found: cannot correct → record as `BLOCKED` in middleware_report.json. Do not modify the item in image_prompts.json (consistency-validator handles it).

---

## Processing Rules

- Banned word substitution: **auto-applied** (no semantic judgment)
- Schema errors: **mark BLOCKED** (cannot auto-correct)
- shot_type errors: **mark BLOCKED** (cannot auto-correct)

---

## middleware_report.json Schema

```json
{
  "episode_number": "001",
  "processed_at": "<ISO 8601>",
  "total_prompts": 20,
  "replacements_made": 0,
  "blocked_count": 0,
  "scan_confidence": "best-effort",
  "note": "LLM-based scan. Edge cases (case variations, partial words) may have been missed.",
  "status": "PASS",
  "replacements": [
    {
      "shot_id": "ep001_s03_img02",
      "field": "prompt",
      "original_fragment": "walking toward the counter",
      "replaced_with": "standing toward the counter"
    }
  ],
  "blocked": [
    {
      "shot_id": "...",
      "reason": "invalid shot_type: close-up-single",
      "action": "passed_to_consistency_validator"
    }
  ]
}
```

## status values
- `PASS`: substitutions applied, no BLOCKED items
- `PASS_WITH_REPLACEMENTS`: substitutions made (within normal range)
- `HAS_BLOCKED`: BLOCKED items exist → consistency-validator processing required

---

## Screen Output

```
=== Prompt Middleware: ep{NNN} ===
Total checked: 20
Banned word substitutions: {n}
BLOCKED (schema/shot_type errors): {n}
status: {PASS/PASS_WITH_REPLACEMENTS/HAS_BLOCKED}
```
