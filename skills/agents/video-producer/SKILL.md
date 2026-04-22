# video-producer

**Purpose:** Orchestrate TTS audio import and image insertion into a video editor project, producing a validated modified project file ready for final export.

**Dependencies:**
- `validator/validate.py` — 10-item structural validation
- Claude agent framework (Task sub-agent spawning)

**Inputs:**
- `{episode_dir}/3-visual/output/image_metadata.json` — cropped image paths (from electron-crop-app)
- `{episode_dir}/3-visual/image_prompts.json` — script_lines anchoring data
- `{episode_dir}/2-script/blackbar_cues.json` — text overlay insertion points
- `{episode_dir}/2-script/final_script.md` — narration text
- `{project_path}` — user-provided project file (TTS audio already inserted by user in the app)

**Outputs:**
- `{episode_dir}/5-project/modified_project` — validated, production-ready project file
- `{episode_dir}/5-project/production_log.md` — phase-by-phase execution log

**How it connects:**
- Upstream: `visual-prompter` + `cdp-web-automation` (produce image files), `audio-subtitle-sync` or TTS provider (user imports audio manually into video editor)
- Downstream: User opens modified_project in video editor, exports final video for video platform upload
