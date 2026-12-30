# Cinematic Video Prompt Method

Model-neutral method. Apply target tool syntax, limits and reference system from video-tools.md on top, never instead.

## Core laws
1. Start image first. Approve the still, then describe only motion to the end state. A prompt cannot rescue incompatible frames.
2. Identity from references, not adjectives. Approved image holds the face; prompt directs motion and repeats only persisting traits.
3. One mini-scene, one continuous shot, one main action, one main camera move. Split complex action into chained clips.
4. Every clip changes something. Name peak moment and final image before writing.
5. Show, do not tell. Emotion becomes gaze, breath, pause, posture, object handling. Reaction needs a visible trigger first.
6. No implicit memory between generations. Every prompt self-contained with references, identity, geography, end state.
7. Two layers: full lock sheet for approval and QA, model-ready prompt compressed by splitting the clip, never by deleting count, identity, path, end state or forbidden actions.

## Workflow
Shot contract: subjects and count, primary action in causal order, positions, ending state, inclusions and exclusions. Storyboard stills approved before video. First and last frames same aspect, cleaned of UI, borders, watermarks. Fill lock sheet completely. Approval gate: show frames, character cards, element inventory, full exact prompt never a summary, model, duration, aspect, cost, balance. Generate once, second take needs approval. Report credits spent and balance after. QA frame by frame, any failed lock rejects the take.

## Scene anatomy, shot card
Beat: what changes. Function: establish, power, pressure, detail, reaction, shift, impact, aftermath, exit. Emotion as physics: one or two visible cues. Frame: shot size, camera height, subject placement, negative space, where eye lands first. Camera and its reason: movement answers what changed. Action: exact physical event. Light and colour tied to surfaces. Sound. Peak and final image. Three-detail check: environmental pressure, physical micro-action, sound or visual motif. Blocking relative to stable objects, camera one side of action axis so direction never flips.

## Reference roles and identity
One role per reference, one line each: face sheet defines face only, outfit sheet defines clothes only, environment defines place and light, start frame is first frame, end frame is last frame, style reference is style only. State what not to take from each. One single-person reference never defines two characters together. Split identity: face sheet large head views several angles even light no clothes; outfit sheet front and back no head; optional full-body sheet. Packet order face, portrait, outfit, body. Tight budget drop body first, then portrait, never face sheet. Bind jobs in prompt. Reinforce persisting traits lightly, identically every clip, never contradict reference. Separate characters by silhouette, hair, gear. Age stages get own sheets. On-screen text not protected by locks: quote exact copy, inspect frames, or add verified text in post.

## Character cards, right to left
Name by position in approved frame: Character R rightmost, M middle, L leftmost. Same names in first frame, action, last frame, QA. Count as arithmetic: 7 boys total, 3 main plus 4 seated, no eighth boy. State entering, leaving, forbidden extras.
Card per character: name, start position, apparent width and height, height order, age and build, hair, face visible or hidden, head angle, body and feet direction, stance, gaze, arms and hands, posture, clothing type colours fit details, prop colour pattern size start and end place, shoes, walking path, turning direction, entry side or corner, final position, final gaze, final action, forbidden changes. Incomplete card means incomplete prompt.

## Element locks, sizes and places
Inventory everything that can drift: people, background people, props with owner and side, doors, windows, walls, floor, furniture count capacity orientation open entry side, clock, board, cabinet, books, plants, signs. Name likely inventions as forbidden additions.
Measure on normalized 0 to 1000 canvas: name, count, x_min, y_min, x_max, y_max, width percent, height percent, centre, estimated real size, place, colour and material, must not change.
Three locks: frame lock apparent position and size; relative lock against stable neighbour; real-world lock equal doors equal, benches keep length, height order kept, clock round same place. Perspective: apparent size changes naturally with camera move, lock real proportions and alignment, not frame percentage. Close with: no element grows, shrinks, stretches, morphs, or changes count. Geometry must cohere: lens, shot size, distance, spacing are one geometry.

## Motion steps
Stages, one primary change each, observable end state. One movement per sentence, physical verb, direction, speed, body part. Concrete verbs: slams, pivots, lunges, staggers. Describe path not only destination: side, corner, step count, starting foot, step length, speed, turn angles, pauses, what body goes around, what must never be crossed or passed through. Prop: start place, removal hand, strap order, path, placement hand, exact end place, never teleport or change owner. Knee bend, sitting, head turn angle and timing, gaze movement. Write motion not outcomes. Delegate predictable physics in one or two words, fix unguessable intent explicitly. Micro-motion: blink, breath, hair, fabric. Contact physics: gravity, foot contact, furniture contact, prop weight, contact shadows, occlusion, feet never slide or float. Only camera-visible events in prompt. Dense event list means split clip. End on held settled state.

## Camera and lighting
Camera first in model prompt: shot size, movement, direction, speed, end framing. Separate subject, camera, scene motion, style into distinct sentences. One primary move per shot. Specify, do not admire: low-angle tracking push toward doorway, hard light upper left one practical lamp. Lens as focal feel 24 wide, 35 normal, 50 or 85 portrait, macro, no brand names. Focus target start and end, depth of field. Money shot technique named: one-take, dolly zoom, aerial, FPV, bullet time, handheld with shake amount, speed ramp. Lighting five answers: source, direction, hardness, colour, where shadows fall and bounce. Night names actual sources, faces readable.

## Realism, anti-AI-look
Realistic word does almost nothing. Describe capture. Choose one capture identity whole piece: polished cinematic, or recording device phone, action camera, broadcast, CCTV, dashcam, webcam, camcorder. Never blend by accident. Device realism: provenance who pressed record why device era; evidence objects proving place weather time plus background process moving independently; acquisition physics noise, blown sky, auto-exposure pumping, fisheye, tilt, handshake; continuity causality plus one recording irregularity; environmental sound device would record; credible recording boundary.
Avoid CGI words: cinematic, epic, 8k, ultra-detailed, masterpiece, dramatic rim light, lens flare, anamorphic, HDR, octane, hero shot. Use: real documentary footage on location, ordinary soft daylight, natural colours, realistic exposure, real skin pores, dust and wear, ordinary people not posing, nobody looks at camera, no stock look, no readable signage, not CGI.
Natural colour beats heavy grade, saturation near 1.0 contrast near 1.03. State real sizes for scale. Ordinary reactions. Prevent artifacts: no invented logos, no readable signage add text in edit, physical materials not hologram, asymmetry, named night light sources. Keyframes from photographic still, later keyframes by editing approved frames.

## Audio rules
Decide policy before writing, state in prompt. No generated speech unless dialogue approved. Narration later means environment only or intentional silence. Every sound ties to visible or stated off-screen source, recording mode named. Exclude music, effects, narration unless requested, check QA, mute or reject. Dialogue exact words only, speaker voice one line, who speaks who silent. Silence explicit: AUDIO: Intentional silence.

## Forbidden actions, dedicated section
Separate section, never hidden in action. Cover extra duplicate missing person, extra limbs fingers, appearing disappearing objects, morphing teleporting melting identity clothing drift, passing through bench desk door wall person, climbing furniture, floating sliding feet, prop teleport owner colour change, door window bench clock resizing moving count change, clothing hair shoe backpack colour change, height order change, text UI watermark logo signage unless intentional exact text, generated speech or music when not approved, camera cut zoom shake axis flip when not approved.
Translate per model: negative field only where supported. Else positive states, negation injects forbidden token: holster clipped both hands empty; count equation plus same seven boys every frame. Delete sentence that caused a problem rather than adding do not. Pair exclusion with positive replacement.
Text policy near top: NO TEXT IN THE IMAGE, or INTENTIONAL TEXT exact words surface placement no other text.

## Assembly order
1 Format duration aspect capture identity one continuous shot. 2 Reference roles. 3 Count lock arithmetic. 4 Character cards right to left compressed. 5 Environment lock. 6 Size and position lock. 7 Action timeline stages trigger before reaction. 8 Camera timeline. 9 Lighting. 10 Exact end state held. 11 Forbidden translated per model. 12 Audio policy. 13 Maintain consistency sentence.
Weight at start, natural language over tag spam, no contradictions. Duration aspect resolution fps in settings where platform provides them.

## Continuity
Exit frame equals next entry. Extract last frame, clean, approve, supply as next start. Anchor identity to approved reference not drifted frame; fix drift by image edit against reference before chaining. Repeat identical subject description and reference packet every clip. Track state: positions, who holds what, wardrobe, set, light direction, eyelines, props.

## QA checklist
Frames at 0, every second, final. Count, height order, identity, clothes, shoes, prop owner end places. Doors equal alignment, windows benches clock count position shape time. Entry paths, nobody through anything. Final gaze body angle focus held state. Added vanished elements, text UI watermark logos. Aspect, added voice music, audio sources. Hands finger count joints logic. Realism capture identity natural colour faces readable night. Peak present final image planned. Credits spent balance. Accept or reject exact failure named.

## Failure fixes
Face drift: face sheet plus portrait every clip, shorten text, re-anchor original, fix exit frame by edit. Extra missing person: arithmetic count, entering leaving, background specified. Element morph: same canvas, measurements, relative and real locks, split clip. Through furniture: side corner steps turns never-cross list, one action. Prop teleport: full prop path per card. Warped face hands: one action one move micro-motion hands real grip. Flat AI look: named light, capture flaws, natural colour, delete booster words. Direction flip: camera one side of axis, block against objects. Reaction no cause: trigger first. Invented dialogue music: explicit audio block exact words silence. Garbled text: no signage, text in post. Stall: state change peak final image three-detail. Prompt ignored: weight start natural language split clips remove contradictions. Night black: practical sources faces lit. Exit will not chain: static hold final stage extract clean approve.
