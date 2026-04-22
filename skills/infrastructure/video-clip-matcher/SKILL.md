# video-clip-matcher

## Purpose
Deterministic Python scripts that match generated image files to video editor clips using `script_lines` as a 1-indexed anchor — replaced a 146k-token LLM agent call with a zero-token deterministic operation.

## Dependencies
- Python ≥ 3.9
- Standard library only (`json`, `pathlib`, `shutil`)
- Input files produced by the LLM visual director agent (see Inputs)

## Inputs / Outputs
| Direction | Format | Description |
|-----------|--------|-------------|
| Input | `video_editor_clips.json` | Clip data read from the video editor project file (`read_project.py`) |
| Input | `image_prompts.json` | LLM output: array of `{ script_lines: [int], image_path: str, ... }` |
| Input | `sfx_plan.json` (optional) | LLM output: array of `{ script_lines: [int], sfx_name: str, ... }` |
| Input | `project.json` | Video editor project data file |
| Output | Modified `project.json` | With image references and/or SFX inserted at correct clip positions |
| Output | `project.proj` | Updated project file via `write_project.py` |

## How it connects
- **Upstream**: `visual-director` / `visual-director-oil` agents produce `image_prompts.json` with `script_lines` fields
- **Upstream**: `cdp-web-automation` module produces the actual image files referenced in `image_prompts.json`
- **Upstream**: `read_project.py` must run first to produce `video_editor_clips.json`
- **Downstream**: `write_project.py` writes the modified project for the video editor to open
- **Downstream**: `validate_project.py` checks the updated file's integrity before opening

## Key implementation detail
`script_lines` is a **1-indexed sentence pointer** set by the LLM image director during the visual planning phase. It references the sentence position in the narration script (e.g. `[3, 4]` means "this image illustrates sentences 3 and 4"). `text_match.py` maps these sentence indices to clip positions using the clip's own script line metadata — exact integer matching, no fuzzy search.

**Pattern**: "LLM decides WHAT (image_prompts.json with script_lines), the script executes HOW" — the LLM never touches the project file directly.

**`insert_sfx.py`** follows the same pattern for sound effects: `sfx_plan.json` (LLM output with `script_lines` + `sfx_name`) → deterministic SFX insertion into `project.json`.
