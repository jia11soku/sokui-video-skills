---
name: sokui_video_pipeline
description: Plan, generate, quality-check and finish AI product videos. Viral-video teardown, one-to-one replication, storyboard review gates, dense frame QA. Use for every product-video task.
---

# Video Production Pipeline

## Plan before generating
- Write the script and shot plan first; wait for user confirmation before generation when that gate is set.
- Lock product identity, model identity, scene, action order, duration, aspect ratio, subtitles and voiceover. Name every deliberate change from a reference video.
- State route, duration, cost and QA plan before generating. Never spend paid credits or free uses without confirmation.

## Director questions (original/creative videos)
- Offer 3 viewpoint/camera options first, then light, expression and contact details. Replicas follow the teardown, no questions.
- Prompt completeness check: camera, light, action direction, contact, expression — one hard instruction each. No thousand-word bilingual prompts to local models.
- Confirm the first frame before generating; fix single shots, never redo the whole clip.

## Choosing the generation route
- Planning layer: idea, script, storyboard, art direction. Generation layer: prompts, clips, stitching, frame QA. Finishing layer: editing, beats, subtitles, voiceover, export.
- Local ComfyUI MiniMax when connected and requested; verify host/service online before promising results. FFmpeg for assembly and export checks.
- Never convert unverified token/price claims into a promised number of videos; state source and date.

## Frame-by-frame QA
- Extract frames densely (≥4 fps for complex action); never claim "no clipping" from sparse thumbnails.
- Check hands, fingers, faces, product shape, logos, text, props, contact points and continuity across the whole clip.
- Verify actions happen in order; flag objects that appear, vanish, teleport, change size/material or stick to the wrong surface.
- Report residual defects with timestamps; verify final file plays and matches duration/dimensions/format.

## Viral-video teardown and replication
- Watch the full reference / dense frames. Break down each shot: time range, shot scale, camera and movement direction, subject action and direction, contact/collision, light and color, ambience.
- Write actions as time + camera + action direction + contact. Ban empty adjectives.
- Filter out watermark, subtitles, stickers, trademarks and PiP talking heads unless explicitly kept; keep everything else one-to-one.
- Split by shot within the model limit (Seedance 15s chaining, Gemini Omni 4–20s, local MiniMax short shots). Never overload one generation.
- No BGM/dialogue unless requested; subtitles/voiceover/CTA in post.
- Shot economy: max 4–5 core shots per 20s, 3–5s each; key selling actions need the full process chain and enough seconds.

## Input pack and storyboard review gate
- Standard input pack: 1 reference video + ~7 product images (front/side/open/detail/handheld/packaging/scene) + 1 character confirmation sheet + variable table. Fill gaps before starting.
- Character confirmation sheet: three-view + hand close-up + face close-up on one sheet; generate and verify likeness against reference photos before splitting shots; same sheet through every shot. Full/half-body photos have too little face area to lock identity.
- Variable table first: product, spec, price, region, language, packaging form, person, scene. Keep the reference rhythm and shot functions; swap only variables. Clear variable conflicts (can vs bag pricing, tear-bag action on a can) before generation; models inventing packaging is a known defect.
- Dialogue landing points: record which shot each line lands on; rewrite voiceover for the new product/price/region/language; never clone the original host's voice. Silent versions stay closed-mouth throughout, dub in post.
- Review gate never skipped: produce all storyboard images first, check product structure/packaging/face/action logic/price units shot by shot, fix, then generate video.
- Save credits: teardown and storyboard locally; feed the generator storyboard images + prompts only, not the whole reference video.
- Fission reuses one teardown with swapped variables; never claim batch capability before testing it.

## Keyframes and realism
- Keyframes must be photorealistic and integrated: real reference frames or fully generated scenes. Never cut-out product pasted on a background, cartoon props, white edges or missing contact shadow.
- QA checks realism and product integration, not only clipping. Report residuals with timestamps.
- Local MiniMax: native 736×1280 center-crop to 720×1280, ~24fps, ~10 steps, variable frame counts matched to action.

## Material pack (evaluate per model, never blindly)
- Industrial sheet / storyboard / person / props / usage images help multi-material models (Seedance). Text-heavy sheets risk gibberish and storyboard grids risk collage copying on reference-image models; prefer one clean product reference + prompt. First/last-frame modes need usage keyframes most.
- Skip non-applicable items with a reason. Prefer real product/reference frames cropped clean over generated three-views (generated views have changed product structure before).
- Material–prompt conflict audit before generation: every key object in the prompt needs a reference image or the shot is cut; product appearance must be consistent across images; crop out titles/watermarks/marketing text.

## Wan 2.2 Fun-Control pitfalls
- Fun-Control is controlled redraw, not native I2V: without a control video the picture barely moves. Control source must be continuous real-footage motion; never fake it by 2D-warping static images.
- If model capability mismatches the need, stop and report; never fake motion with cheap image processing.
- First frames: raw smartphone UGC look, no filters/beauty/3D-render plastic feel.
- Dynamic realism has QA veto over correct stills.
- Per segment: Fun-Control only when reference motion and outline are correct; MiniMax first/last-frame for structure/text/logo changes.

## Alternatives
- Split complex actions into shorter clips; stitch only after each clip passes QA.
- Composite real product imagery or text in post when generated logos/small text keep morphing; never use cut-out stills as generation keyframes.
