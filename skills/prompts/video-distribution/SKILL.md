# video-distribution

**Purpose:** Generate 3 thumbnail concept variants (with predicted CTR), 5 title variants applying mobile 40-character and psychology rules, SEO keyword cluster, 15-20 tags, and a description template with timestamps and CTA — all calibrated to video platform's 2025 satisfaction-survey penalty system.

**Dependencies:** WebSearch, WebFetch, Read, Write

**When to use:** After video is produced and ready for upload.

**Inputs:**
- Video topic and key content highlights
- `{channel_dir}/experiment-log.md` — previous CTR experiment results (must be maintained by user)
- `{channel_dir}/channel-context.md` — channel audience and brand guidelines

**Outputs:**
- Thumbnail concept brief (3 variants with CTR prediction, AI image generation hints)
- Title variants (5 versions with psychology type and CTR estimate)
- Tag list (15-20 tags, priority ordered)
- Description template (with keyword-optimized first line, body, timestamps, CTA)

**How it connects:**
- Upstream: entire production pipeline (needs completed video content to make accurate promises)
- Downstream: video platform Studio upload

**Key design decision:** All thumbnail and title suggestions are blocked from making promises the video cannot keep. The video platform 2025 satisfaction survey penalty system reduces video promotion by 15-25% when viewer experience does not match thumbnail/title expectations.

The mobile 40-character rule is a hard constraint: video platform truncates titles after approximately 40 characters on mobile search results. All title variants place the primary keyword within the first 40 characters.

The experiment-log.md dependency creates a feedback loop: past CTR experiment results gate current suggestions. A thumbnail pattern that tested at <3% CTR must not be reproduced regardless of theoretical appeal.

**Known failure modes:**
- Thumbnail generated without experiment-log.md → high risk of repeating low-performing patterns
- Titles that test well on desktop (long, descriptive) test poorly on mobile — always verify the 40-character preview
- Tag count over 20 → video platform classifies as keyword spam, reducing search visibility
