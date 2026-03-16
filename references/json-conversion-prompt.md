Use this prompt with a large model after Gemini produces the markdown script.

---

Convert the provided interview edit script into valid JSON that conforms to the given JSON schema.

Requirements:
1. Output JSON only.
2. Do not use markdown fences.
3. Do not add commentary.
4. Keep all timecode fields in HH:MM:SS:FF.
5. Keep frame numbers as integers.
6. Preserve exact quote text from the script.
7. Keep one segment object per timeline segment.
8. Put interview structure on main video track and B-roll on overlay track.
9. Include intro/outro/title placeholders.
10. Include SFX and music entries with fade durations.

Inputs:
- JSON schema: {{SCHEMA_JSON}}
- Script markdown: {{SCRIPT_MARKDOWN}}
- Project metadata:
  - fps: {{FPS}}
  - main_track: {{MAIN_TRACK}}
  - broll_track: {{BROLL_TRACK}}
  - sfx_track: {{SFX_TRACK}}
  - music_track: {{MUSIC_TRACK}}

Validation checklist before final output:
- Schema-compatible keys and types.
- No null for required fields.
- Timeline start/end consistency.
- Source references are present for each spoken segment.
