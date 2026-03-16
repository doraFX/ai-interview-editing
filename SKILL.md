---
name: ai-interview-editing
description: Rapid workflow for converting raw user-interview videos into edit-ready scripts and timeline JSON. Use when Codex needs to preprocess footage with ffmpeg, transcribe audio to SRT, summarize non-interview visuals from interval screenshots, ask Gemini for quote-level edit scripts with exact source timecode/frame and audio cues, and generate strict JSON for Premiere, DaVinci Resolve, CapCut, or Final Cut execution.
---

# AI Interview Editing

Turn raw interview footage into an execution-ready edit package: transcript, SRT, visual log, script, and timeline JSON.

## Collect Inputs
- Collect all source videos and identify a stable `clip_id` for each file.
- Collect project constraints:
  - target duration
  - audience
  - tone/style
  - language
  - platform ratio (16:9, 9:16, 1:1)
  - expected output FPS
- Collect edit preferences:
  - subtitle style
  - music style
  - SFX density (light/medium/heavy)
  - required placeholders (intro/outro/title/lower-third/logo CTA)

## Produce Required Outputs
- Generate `transcripts/*.srt` for all interview speech.
- Generate `visual-log/*.md` for every clip, based on screenshots every 10 seconds.
- Generate `script/interview-script.md` with exact quote mapping and source traceability.
- Generate `json/edit-plan.json` that follows [references/edit-plan-schema.json](references/edit-plan-schema.json).

## Execute Workflow (Strict Order)
1. Preprocess video and audio.
2. Transcribe audio and export SRT.
3. Build visual logs using interval screenshots and AI tagging.
4. Draft script with Gemini using transcript + visual logs + style brief.
5. Convert script to strict JSON with a large model.
6. Execute in NLE timeline.
7. Add SFX/music with timing rules.
8. Perform manual fine tuning and quality pass.

## Step 1: Preprocess with ffmpeg
Use lower-bitrate proxy video for speed and MP3/WAV for ASR.

```bash
# Proxy video (faster AI ingestion and preview)
ffmpeg -i INPUT.mp4 -map 0:v:0 -c:v libx264 -preset veryfast -crf 32 -an OUT_PROXY.mp4

# Speech-friendly audio for ASR
ffmpeg -i INPUT.mp4 -vn -ac 1 -ar 16000 -b:a 64k OUT_AUDIO.mp3
```

Prefer one output folder per clip:
- `work/<clip_id>/proxy.mp4`
- `work/<clip_id>/audio.mp3`
- `work/<clip_id>/frames/`
- `work/<clip_id>/transcript.srt`
- `work/<clip_id>/visual-log.md`

## Step 2: Transcribe and Export SRT
- Run ASR on each `audio.mp3`.
- Keep word-level timestamps if available.
- Export:
  - raw transcript (full text)
  - SRT (for timeline/subtitles)
- Enforce transcript integrity:
  - keep filler words only when they affect meaning or rhythm
  - normalize obvious ASR errors
  - never invent missing speech

## Step 3: Screenshot Every 10 Seconds and Tag Visual Type
Extract interval frames:

```bash
ffmpeg -i INPUT.mp4 -vf fps=1/10 -q:v 2 frames/frame_%06d.jpg
```

For each frame, ask a vision model:
- what is shown
- whether it is interview A-cam, interview B-cam, B-roll, screen recording, event scene, product close-up, or other
- whether it is suitable as cutaway/overlay

Write a compact `visual-log.md` per clip:
- timestamp bucket
- visual category
- scene summary
- suggested use (main, cutaway, atmosphere, bridge)

If frame-level mapping is approximate, mark confidence.

## Step 4: Use Gemini to Draft the Full Edit Script
- Use the latest generally available Gemini model in the runtime environment.
- Load and fill [references/gemini-script-prompt.md](references/gemini-script-prompt.md).
- Provide:
  - project brief and style constraints
  - all SRT files
  - all visual logs
  - clip metadata (duration, fps, aspect)

Require Gemini output to include:
- complete segment-by-segment script
- exact spoken quote for each segment
- source `clip_id` + source in/out timecode + frame numbers
- SFX suggestions and trigger moments
- music style per segment
- B-roll/empty-shot instructions with placement

Never allow quote hallucination. Every quoted line must map to transcript evidence.

## Step 5: Convert Script to Strict JSON
- Use a large-context model to convert `interview-script.md` into structured JSON.
- Load schema: [references/edit-plan-schema.json](references/edit-plan-schema.json).
- Use prompt: [references/json-conversion-prompt.md](references/json-conversion-prompt.md).
- Enforce strict output:
  - valid JSON only
  - no markdown fences
  - no explanatory prose

## Step 6: Execute in NLE
Build timeline using this baseline mapping:
- V1: interview primary structure (talking head/main narrative)
- V2: B-roll and empty shots overlay
- A1: dialogue sync audio
- A2: SFX
- A3: music bed

Apply placeholders:
- intro
- outro
- title cards
- lower thirds
- CTA blocks

Apply subtitles from SRT with the style in the script/JSON.

## Step 7: Place SFX and Music
- Align SFX with action peaks:
  - detect waveform peaks/transients around intended action points
  - place SFX within plus/minus 3 frames of trigger
- Generate music with AI tools (for example Suno) in the requested style.
- Place music by segment mood.
- Fade music in/out at segment boundaries using 2-5 second ramps.

## Step 8: Manual Fine-Tune
Perform human pass for:
- pacing and breath timing
- emotional continuity
- subtitle readability
- audio masking/clashes
- legal and brand-safe review

## Quality Gates
- Enforce traceability for every spoken sentence:
  - `clip_id`
  - source timecode in/out
  - source frame in/out
- Reject any script that includes lines not found in transcript evidence.
- Keep JSON schema-valid before import.
- Keep timeline frame rate consistent across all fields.

## Failure Handling
- If ASR quality is poor, re-export audio with stronger denoise and re-transcribe.
- If visual tagging is noisy, increase sampling for problematic clips (for example 1 frame per 5 seconds).
- If script exceeds target duration, run one compression pass that preserves key claims and emotional arc.
- If JSON fails import, validate required keys and timecode format first.

## Use Reference Files
- Use [references/gemini-script-prompt.md](references/gemini-script-prompt.md) to generate script output format.
- Use [references/json-conversion-prompt.md](references/json-conversion-prompt.md) to force strict JSON conversion.
- Use [references/edit-plan-schema.json](references/edit-plan-schema.json) as import contract for downstream editing tools.
