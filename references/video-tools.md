# Video Tools: Prompting Rules

Extracted only from the eleven local tool skill files listed in SOURCES.md. Those files share an identical assembly, locks and audit; only the method paragraph differs per tool. Where a limit is not in the file it is marked unverified. Check the live tool surface before generation or credit spend.

## Shared assembly, all tools

1. Reference map: start frame role, each character sheet role, environment or color reference role.
2. Count equation and position map: exactly named people, no extra, no duplicate, no missing.
3. Locked environment, color, clothes and faces from approved start frame. Reference sheet is identity only, never shown in scene.
4. Timed beats: beginning state, one main action, reaction or final state.
5. Gaze map per person; nobody looks at camera unless directed.
6. Camera: exact movement or locked-off, framing unchanged.
7. Audio: intentional silence or almost silent ambience when narrator carries the scene; no dialogue words, no music unless directed. Strip generated voice in edit.
8. Forbidden list: extra person, duplicate person, face change, cartoon, orange cast, camera gaze, animal expression, text, logo, watermark, dialogue words.
9. Settings line outside prompt: duration, aspect, resolution, model, cost check.

Shared locks: exact sheet faces and clothes, same room and light and color tone, simple environment with only named objects, photorealistic documentary look, natural skin and cloth, no CGI gloss. Show full prompt and exact input images to the owner before credit spend. Report credits before, cost, and after. Reject extra person, changed face, cartoon, camera gaze, wrong count, wrong tone, dialogue audio.

Pre-generation audit: read prompt against approved image and sheets, count people, check gaze and who must not look at whom, check audio, model allowed, credits.


## Grok Imagine

- Source skill: grok_imagine_video_prompt
- Prompt structure: Mode and reference roles first. Short literal scene, one primary action, timed beats, camera last.
- Reference inputs: Modes: text-to-video, image-to-video, reference, edit. Max references not stated, unverified.
- Duration and limits: Not stated, unverified. Confirm live.
- Negative handling: No separate negative field stated. Forbidden list inside brief. Unverified.
- Note: Banned for Baba Hassan unless Diba explicitly overrides that named build. Warn before use.
- Consistency: shared locks above plus the tool structure in this section.
- Failures: shared reject list; fix is reject, re-audit, re-show owner. Tool specific fixes beyond the method above are not stated in source, unverified.

Copy-ready skeleton:
```text
Tool: Grok Imagine. Mode: [mode]. Reference roles: [start frame] [character sheets] [environment]
Count and positions: [exactly named people]
Locked: [environment, color, clothes, faces]
Beats: [beginning] then [one main action] then [final state]. Gaze: [per person]
Camera: [exact move or locked-off]. Audio: [silence or exact lines]
Forbidden: extra person, duplicate, face change, cartoon, orange cast, camera gaze, text, logo, watermark, dialogue words
Settings outside prompt: [duration] [aspect] [resolution] [model] [cost check]
```

## Muse Video

- Source skill: muse_video_prompt
- Prompt structure: Character first, camera second. Beat 1 setup, beat 2 action, beat 3 reaction. Image-to-video: motion and locks only, do not invent a new scene.
- Reference inputs: Name every reference file role. Max not stated, unverified.
- Duration and limits: Not stated, unverified.
- Negative handling: No separate negative field stated. Unverified.
- Note: No dedicated Muse Video skill found in source file; claims beyond method unverified.
- Consistency: shared locks above plus the tool structure in this section.
- Failures: shared reject list; fix is reject, re-audit, re-show owner. Tool specific fixes beyond the method above are not stated in source, unverified.

Copy-ready skeleton:
```text
Tool: Muse Video. Mode: [mode]. Reference roles: [start frame] [character sheets] [environment]
Count and positions: [exactly named people]
Locked: [environment, color, clothes, faces]
Beats: [beginning] then [one main action] then [final state]. Gaze: [per person]
Camera: [exact move or locked-off]. Audio: [silence or exact lines]
Forbidden: extra person, duplicate, face change, cartoon, orange cast, camera gaze, text, logo, watermark, dialogue words
Settings outside prompt: [duration] [aspect] [resolution] [model] [cost check]
```

## Kling

- Source skill: kling_video_prompt
- Prompt structure: Scene, subject, action timeline, camera, audio, technical. Image-to-video preserve identity and layout, describe evolution only.
- Reference inputs: Shared reference map. Max not stated, unverified.
- Duration and limits: Not stated. High adherence when available for exact choreography, no numeric cfg in file.
- Negative handling: Negative prompt stated: morphing, cartoon, extra people, camera gaze, plus shared forbidden list.
- Note: Locked-off static tripod when same framing wanted.
- Consistency: shared locks above plus the tool structure in this section.
- Failures: shared reject list; fix is reject, re-audit, re-show owner. Tool specific fixes beyond the method above are not stated in source, unverified.

Copy-ready skeleton:
```text
Tool: Kling. Mode: [mode]. Reference roles: [start frame] [character sheets] [environment]
Count and positions: [exactly named people]
Locked: [environment, color, clothes, faces]
Beats: [beginning] then [one main action] then [final state]. Gaze: [per person]
Camera: [exact move or locked-off]. Audio: [silence or exact lines]
Forbidden: extra person, duplicate, face change, cartoon, orange cast, camera gaze, text, logo, watermark, dialogue words
Settings outside prompt: [duration] [aspect] [resolution] [model] [cost check]
```

## Seedance

- Source skill: seedance_video_prompt
- Prompt structure: Subject plus action, scene, style, camera, audio. Visible events in temporal order, one shot unless multi-shot directed.
- Reference inputs: Bind every reference with @Image role: start frame, character sheets, environment. Max not stated, unverified.
- Duration and limits: Not stated, unverified.
- Negative handling: No separate negative field stated. Unverified.
- Note: Reference binding is the consistency core.
- Consistency: shared locks above plus the tool structure in this section.
- Failures: shared reject list; fix is reject, re-audit, re-show owner. Tool specific fixes beyond the method above are not stated in source, unverified.

Copy-ready skeleton:
```text
Tool: Seedance. Mode: [mode]. Reference roles: [start frame] [character sheets] [environment]
Count and positions: [exactly named people]
Locked: [environment, color, clothes, faces]
Beats: [beginning] then [one main action] then [final state]. Gaze: [per person]
Camera: [exact move or locked-off]. Audio: [silence or exact lines]
Forbidden: extra person, duplicate, face change, cartoon, orange cast, camera gaze, text, logo, watermark, dialogue words
Settings outside prompt: [duration] [aspect] [resolution] [model] [cost check]
```

## Gemini Omni / Google Vids

- Source skill: gemini_omni_google_vids_prompt
- Prompt structure: Confirm surface, model, mode, segment length first. Self-contained prompt, canonical character names, audio silence block, continuity audit.
- Reference inputs: Max references and child-image refusal must be checked live; number not stated. Never use wording tricks to bypass refusal.
- Duration and limits: Segment length confirm first, no number in file. Report seconds before, cost, after.
- Negative handling: No separate negative field stated. Unverified.
- Note: Storyboard approval before generation.
- Consistency: shared locks above plus the tool structure in this section.
- Failures: shared reject list; fix is reject, re-audit, re-show owner. Tool specific fixes beyond the method above are not stated in source, unverified.

Copy-ready skeleton:
```text
Tool: Gemini Omni / Google Vids. Mode: [mode]. Reference roles: [start frame] [character sheets] [environment]
Count and positions: [exactly named people]
Locked: [environment, color, clothes, faces]
Beats: [beginning] then [one main action] then [final state]. Gaze: [per person]
Camera: [exact move or locked-off]. Audio: [silence or exact lines]
Forbidden: extra person, duplicate, face change, cartoon, orange cast, camera gaze, text, logo, watermark, dialogue words
Settings outside prompt: [duration] [aspect] [resolution] [model] [cost check]
```

## PixVerse

- Source skill: pixverse_video_prompt
- Prompt structure: Subject, action, environment, camera, style. Literal observable actions, no metaphors, one primary action, max two camera moves, pace words gently or slowly.
- Reference inputs: Shared reference map. Max not stated, unverified.
- Duration and limits: Check credits and duration cost before generate. Short clip plus local extension beats overspend. Watch watermark. Prices not stated.
- Negative handling: Negative prompt kept, contents from shared forbidden list.
- Note: Credit check is mandatory in source.
- Consistency: shared locks above plus the tool structure in this section.
- Failures: shared reject list; fix is reject, re-audit, re-show owner. Tool specific fixes beyond the method above are not stated in source, unverified.

Copy-ready skeleton:
```text
Tool: PixVerse. Mode: [mode]. Reference roles: [start frame] [character sheets] [environment]
Count and positions: [exactly named people]
Locked: [environment, color, clothes, faces]
Beats: [beginning] then [one main action] then [final state]. Gaze: [per person]
Camera: [exact move or locked-off]. Audio: [silence or exact lines]
Forbidden: extra person, duplicate, face change, cartoon, orange cast, camera gaze, text, logo, watermark, dialogue words
Settings outside prompt: [duration] [aspect] [resolution] [model] [cost check]
```

## Runway

- Source skill: runway_video_prompt
- Prompt structure: Image-to-video motion only, 20 to 60 words plus locks in brief. Positive phrasing, then-finally timing, locked camera plainly. Do not redescribe whole image.
- Reference inputs: Shared reference map in brief. Max not stated, unverified.
- Duration and limits: Only stated limit: 20 to 60 word motion prompt. Duration etc not stated.
- Negative handling: Positive phrasing required; forbidden list placement unverified, keep it in brief.
- Note: Ordering tension in source unresolved; flag rather than invent merge.
- Consistency: shared locks above plus the tool structure in this section.
- Failures: shared reject list; fix is reject, re-audit, re-show owner. Tool specific fixes beyond the method above are not stated in source, unverified.

Copy-ready skeleton:
```text
Tool: Runway. Mode: [mode]. Reference roles: [start frame] [character sheets] [environment]
Count and positions: [exactly named people]
Locked: [environment, color, clothes, faces]
Beats: [beginning] then [one main action] then [final state]. Gaze: [per person]
Camera: [exact move or locked-off]. Audio: [silence or exact lines]
Forbidden: extra person, duplicate, face change, cartoon, orange cast, camera gaze, text, logo, watermark, dialogue words
Settings outside prompt: [duration] [aspect] [resolution] [model] [cost check]
```

## Veo

- Source skill: veo_video_prompt
- Prompt structure: Self-contained prompt: camera, action beats, lighting, audio silence block. Storyboard still approved first. No dialogue syntax unless directed.
- Reference inputs: First/last frame and reference plan. Max not stated, unverified.
- Duration and limits: Confirm variant and 4, 6 or 8 second segment live. Which variant allows which length not stated.
- Negative handling: No separate negative field stated. Unverified.
- Note: Audio silence block prevents unwanted dialogue.
- Consistency: shared locks above plus the tool structure in this section.
- Failures: shared reject list; fix is reject, re-audit, re-show owner. Tool specific fixes beyond the method above are not stated in source, unverified.

Copy-ready skeleton:
```text
Tool: Veo. Mode: [mode]. Reference roles: [start frame] [character sheets] [environment]
Count and positions: [exactly named people]
Locked: [environment, color, clothes, faces]
Beats: [beginning] then [one main action] then [final state]. Gaze: [per person]
Camera: [exact move or locked-off]. Audio: [silence or exact lines]
Forbidden: extra person, duplicate, face change, cartoon, orange cast, camera gaze, text, logo, watermark, dialogue words
Settings outside prompt: [duration] [aspect] [resolution] [model] [cost check]
```

## Luma

- Source skill: luma_video_prompt
- Prompt structure: Character first, beat structure, exact camera vocabulary. Motion prompt only for image-to-video.
- Reference inputs: Start and end frame when continuity matters, identity bound to reference. Max not stated, unverified.
- Duration and limits: Not stated, unverified.
- Negative handling: No separate negative field stated, plus no new objects. Unverified.
- Note: No dedicated Luma skill in source; beyond method unverified.
- Consistency: shared locks above plus the tool structure in this section.
- Failures: shared reject list; fix is reject, re-audit, re-show owner. Tool specific fixes beyond the method above are not stated in source, unverified.

Copy-ready skeleton:
```text
Tool: Luma. Mode: [mode]. Reference roles: [start frame] [character sheets] [environment]
Count and positions: [exactly named people]
Locked: [environment, color, clothes, faces]
Beats: [beginning] then [one main action] then [final state]. Gaze: [per person]
Camera: [exact move or locked-off]. Audio: [silence or exact lines]
Forbidden: extra person, duplicate, face change, cartoon, orange cast, camera gaze, text, logo, watermark, dialogue words
Settings outside prompt: [duration] [aspect] [resolution] [model] [cost check]
```

## Pika

- Source skill: pika_video_prompt
- Prompt structure: Character first, one action per beat, exact camera term.
- Reference inputs: Pikaframes style start and end frame for locked composition. Max not stated, unverified.
- Duration and limits: Not stated, unverified.
- Negative handling: Negative locks stated: extra child, cartoon, morphing, camera gaze. Placement unverified.
- Note: Start/end frame locks composition.
- Consistency: shared locks above plus the tool structure in this section.
- Failures: shared reject list; fix is reject, re-audit, re-show owner. Tool specific fixes beyond the method above are not stated in source, unverified.

Copy-ready skeleton:
```text
Tool: Pika. Mode: [mode]. Reference roles: [start frame] [character sheets] [environment]
Count and positions: [exactly named people]
Locked: [environment, color, clothes, faces]
Beats: [beginning] then [one main action] then [final state]. Gaze: [per person]
Camera: [exact move or locked-off]. Audio: [silence or exact lines]
Forbidden: extra person, duplicate, face change, cartoon, orange cast, camera gaze, text, logo, watermark, dialogue words
Settings outside prompt: [duration] [aspect] [resolution] [model] [cost check]
```

## Sora

- Source skill: sora_video_prompt
- Prompt structure: Front-load subject, framing, primary action. Storyboard sections: scene, cinematography, timed beats, audio silence. Single clear action per clip.
- Reference inputs: Shared reference map. Max and reference acceptance not stated, unverified.
- Duration and limits: Duration and resolution are settings parameters, not prompt wishes. Numbers not stated.
- Negative handling: No separate negative field stated. Unverified.
- Note: Never write duration as a wish inside prompt text.
- Consistency: shared locks above plus the tool structure in this section.
- Failures: shared reject list; fix is reject, re-audit, re-show owner. Tool specific fixes beyond the method above are not stated in source, unverified.

Copy-ready skeleton:
```text
Tool: Sora. Mode: [mode]. Reference roles: [start frame] [character sheets] [environment]
Count and positions: [exactly named people]
Locked: [environment, color, clothes, faces]
Beats: [beginning] then [one main action] then [final state]. Gaze: [per person]
Camera: [exact move or locked-off]. Audio: [silence or exact lines]
Forbidden: extra person, duplicate, face change, cartoon, orange cast, camera gaze, text, logo, watermark, dialogue words
Settings outside prompt: [duration] [aspect] [resolution] [model] [cost check]
```

## Missing across all eleven source files

No comparative best-for ranking, almost no duration, aspect, resolution, reference count or credit numbers except Veo segment options and Runway word count. Do not fill gaps from memory; verify live and record the verified value with date in the project notes.
