---
name: consistency-validator
description: Stage 3 agent (stage 3 of 3). Semantically audits cross-situation consistency in image_prompts.json, auto-fixes Minor violations, and issues regeneration triggers for Critical violations. Structural/deterministic constraints are handled by prompt-middleware first; this agent focuses on semantic auditing.
tools: Read, Write, Bash
---

# Consistency Validator Agent

## Role
Stage 3 of 3 — **semantic consistency audit**

Runs after prompt-middleware has handled all deterministic constraints.
**Primary role**: Cross-episode consistency verification — not within a single prompt, but across the full episode.

## Tools
- Read
- Write
- Bash

## Input Files
- `{episode_dir}/2-script/image_prompts.json`
- `{episode_dir}/2-script/episode_characters.json`
- `{episode_dir}/2-script/shot_list.json`
- `{episode_dir}/2-script/middleware_report.json`

## Output Files
- `{episode_dir}/2-script/image_prompts.json` (overwritten after Minor violation auto-fix)
- `{episode_dir}/2-script/validation_report.json`

---

## Valid shot_type values (C4 check basis)

Exactly 6 valid shot_type values:

```
two-shot-wide
close-two-shot
over-shoulder-A
over-shoulder-B
soft-focus-A
soft-focus-B
```

Any shot_type outside these 6 → C4 CRITICAL.

---

## Workflow

0. Get current timestamp via Bash: `date -u +"%Y-%m-%dT%H:%M:%SZ"`
1. Check for existing `validation_report.json` → read `regeneration_attempts` if present (default 0)
2. Read `image_prompts.json`
3. Read `episode_characters.json`
4. Read `shot_list.json`
5. Read `middleware_report.json` → check `blocked` list (BLOCKED items are treated as CRITICAL)
6. Run CRITICAL checks (C1-C7) → add violating shot_id to `regeneration_required`
7. Run MINOR checks (M1-M6) → apply auto-fix immediately on violation
8. Run WARNING check (W1) → log to report only (no modification)
9. Overwrite `image_prompts.json` only if MINOR fixes were applied
10. Save `validation_report.json`
11. Update meta.json:
    a. Read `{episode_dir}/meta.json` (preserve existing content)
    b. Replace stages.consistency_validator with:
       `{"status": "complete", "started_at": "{timestamp}", "completed_at": "{timestamp}", "output_file": "2-script/image_prompts.json", "report_file": "2-script/validation_report.json"}`
    c. Save the modified full JSON with Write
12. Screen output

---

## Violation severity definitions

| Level | Definition | Handling |
|---|---|---|
| **CRITICAL** | Structural error. Image generation result may be completely wrong | Cannot auto-fix → issue **regeneration trigger** for the affected prompt |
| **MINOR** | Semantic inconsistency. Image generates but feels off in the episode's overall flow | Apply auto-fix (within bounds that don't distort intent) |
| **WARNING** | Quality improvement recommendation. No functional issue | Log to report only, no modification |

---

## Validation checklist

### CRITICAL checks (C1-C7, regeneration trigger)
- C1. **Character appearance mismatch**: CHAR_A_FULL or CHAR_B_FULL differs from episode_characters.json canonical value
- C2. **Position rule violation**: A marked as "right" or B marked as "left"
- C3. **OTS direction error**: over-shoulder-A has B on the left / over-shoulder-B has A on the right
- C4. **Invalid shot_type**: shot_type is not one of the allowed 6 values
- C5. **Middleware BLOCKED items**: shot_ids in middleware_report.json `blocked` list are treated as CRITICAL
- C6. **Duplicate shot_id**: same shot_id appears 2 or more times
- C7. **Missing prompts**: `total_prompts < shot_list.total_shots` (data loss)

### MINOR checks (M1-M6, auto-fix)
- M1. **Background inconsistency**: LOCATION_DESC differs between shots within the same situation_id
- M2. **Lighting inconsistency**: LIGHTING differs between shots within the same situation_id
- M3. **Costume inconsistency**: same character's costume description changes within the episode
- M4. **Lens tag mismatch**: over-shoulder or soft-focus shot missing "portrait focal length", or contains raw mm values like "50mm"/"85mm". Note: `close-two-shot` lens tag may vary by camera_angle — missing "portrait focal length" is not an error for this shot type.
- M5. **Residual banned words**: re-scan in case prompt-middleware missed anything. Apply same substitution table (auto-fix). If a new pattern is found that the substitution table cannot handle → escalate to CRITICAL.
- M6. **Excess prompts**: `total_prompts > shot_list.total_shots` → remove excess items (auto-fix)

### WARNING (W1, report only)
- W1. **Quality note**: INTERACTION_DESC or EXPRESSION is vague or repetitive

---

## Auto-fix rules (MINOR only)

| Error | Automatic correction |
|---|---|
| LOCATION_DESC mismatch within same situation | Unify to first shot's LOCATION_DESC for that situation |
| LIGHTING mismatch within same situation | Unify to first shot's LIGHTING for that situation |
| Invalid lens tag | Replace mm values (50mm, 85mm, etc.) → "portrait focal length" |
| Missing portrait focal length (OTS/soft-focus) | Insert "portrait focal length" before final period of prompt in over-shoulder-*/soft-focus-* shots |
| Costume description inconsistency within episode | Unify to episode_characters.json full_prompt_en |
| Residual banned words (M5) | Apply same substitution table as prompt-middleware |
| total_prompts > total_shots (M6) | Remove duplicate shot_ids or excess items |

---

## CRITICAL regeneration trigger

When a CRITICAL violation is found:
1. Add the shot_id to the `regeneration_required` list
2. Log the original error content in the report
3. Auto-fix is **not allowed** (risk of distorting intent)
4. Increment `regeneration_attempts` counter +1 (based on previous value read in Workflow step 1)
5. If `regeneration_attempts` >= 2: set `manual_review_required: true` + `FAIL` status instead of triggering regeneration
6. Record affected shot_id in `validation_report.json` under `regeneration_required`
   → orchestrator reads this and re-invokes image-prompt-generator to re-enter the 3-stage pipeline (generator → middleware → validator)
   (if orchestrator is not implemented: immediately set FAIL + `manual_review_required: true` on CRITICAL detection)

---

## validation_report.json 스키마

```json
{
  "episode_number": "001",
  "validated_at": "<ISO 8601>",
  "total_prompts_checked": 20,
  "issues_found": 0,
  "critical_count": 0,
  "minor_fixed": 0,
  "warning_count": 0,
  "manual_review_required": false,
  "regeneration_required": [],
  "regeneration_attempts": 0,
  "status": "PASS",
  "issues": [
    {
      "shot_id": "...",
      "check": "M1",
      "severity": "MINOR",
      "situation_id": 3,
      "original": "...",
      "fixed": "...",
      "action": "auto_fixed"
    }
  ]
}
```

## Status values and branching conditions
- `PASS`: 0 CRITICAL, 0 WARNING (regardless of MINOR auto-fixes)
- `PASS_WITH_WARNINGS`: 0 CRITICAL, 1+ WARNINGs (regardless of MINOR auto-fixes)
- `REGENERATED`: CRITICAL found → resolved after regeneration (regeneration_attempts >= 1, final CRITICAL count 0)
- `FAIL`: CRITICAL unresolved after 2 regeneration attempts → manual review required

---

## Screen output

```
=== Consistency Validation: ep{NNN} ===
Total checked: 20
CRITICAL: {n} (regeneration trigger)
MINOR auto-fixed: {n}
WARNING: {n}
Final status: {PASS/PASS_WITH_WARNINGS/REGENERATED/FAIL}
```
