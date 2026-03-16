Fill this template and send it to Gemini.

---

You are a senior documentary editor and assistant director. Build a complete interview edit script from transcript and visual logs.

Project brief:
{{PROJECT_BRIEF}}

Target style:
{{STYLE}}

Target duration (seconds):
{{TARGET_DURATION_SEC}}

Output FPS:
{{FPS}}

Platform ratio:
{{ASPECT_RATIO}}

Available clips and metadata:
{{CLIP_CATALOG}}

All SRT content:
{{ALL_SRT_TEXT}}

Visual logs from 10-second screenshots:
{{ALL_VISUAL_LOGS}}

Hard constraints:
1. Use only lines that exist in transcript evidence.
2. For each spoken segment, include source clip and precise source location.
3. Include source timecode IN/OUT and source frame IN/OUT.
4. Mark confidence when frame precision is estimated.
5. Include recommended SFX, music mood, and B-roll placement.
6. Include placeholders: intro, outro, title/lower-third/CTA positions.

Return markdown with exactly these sections:

## 1) Story Arc
- 3-6 bullet points.

## 2) Segment Script Table
Use a markdown table with columns:
segment_id | timeline_in | timeline_out | exact_quote | source_clip_id | source_tc_in | source_tc_out | source_frame_in | source_frame_out | frame_accuracy | visual_type | broll_instruction | sfx_instruction | music_style | subtitle_text

## 3) Placeholder Plan
- intro
- outro
- title cards
- lower thirds
- CTA

## 4) Audio Direction
- SFX map with trigger moments
- Music map by segment mood

## 5) Risk Notes
- Missing footage
- Unclear transcript
- Continuity risks

Do not output JSON in this step.
