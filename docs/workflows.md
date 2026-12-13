# Workflow Catalog

This catalog lists every `*.json` workflow under `workflows/`, including the
upstream/reference workflows kept for comparison. Last checked: 2026-09-17.

Workflow JSON files are ComfyUI graphs. Check each graph's model names, custom
node requirements, input media, prompts, output path, and video settings before
running it. A JSON file being present or structurally valid is not proof that it
will run in a different ComfyUI installation.

## LTX workflows

| Bundle | Workflow | Purpose |
| --- | --- | --- |
| LTX 2.3 claymation demo | `workflows/ltx-2-3-claymation-demo/video_ltx2_3_it2v_prince-does-ai-claymation-demo.json` | LTX 2.3 image/text-to-video claymation-style demo. Uses Video Helper Suite for H.264 MP4 output. |
| LTX 2.3 CozyFelt LoRA | `workflows/ltx-2-3-cozyfelt-lora/CozyFeltLora_ltx2_3_it2v - prince does ai demo.json` | LTX 2.3 image/text-to-video demo using the CozyFelt LoRA. |
| LTX 2.3 IA2V, start frame | `workflows/ltx-2-3-ia2v-start-frame/video_ltx2_3_ia2v_start_frame.json` | Dedicated image-and-audio-to-video graph guided by a start image. |
| LTX 2.3 IA2V, start/middle/last | `workflows/ltx-2-3-ia2v-start-middle-last-frame/video_ltx2_3_ia2v_start_middle_last_frame.json` | Dedicated image-and-audio-to-video graph guided by start, middle, and last images. |
| LTX 2.5 IA2V, start frame | `workflows/ltx-2-5-ia2v/video_ltx2_5_ia2v_start_frame_upscaled_interpolated.json` | Start-image IA2V with imported audio, Crisp Enhance LoRA, latent upscale, RTX 2x, and RIFE 2x output interpolation. |
| LTX 2.5 IA2V, first/last frame | `workflows/ltx-2-5-ia2v/video_ltx2_5_ia2v_first_last_frame_upscaled_interpolated.json` | First-and-last-image IA2V counterpart with the same imported-audio and upscale/interpolation path. |
| LTX 2 camera-control LoRAs | `workflows/ltx-2-camera-control-loras/video_ltx2_3_ia2v_working.json` | LTX 2.3 IA2V workflow for testing jib and dolly camera-control LoRAs. See `docs/videos/ltx-2-camera-control-loras/`. |
| LTX 2.3 IA2V, last frame | `workflows/ltx2.3 ia2v-lastframe/video_ltx2.3_ia2v - working organized + last frame.json` | Organised LTX 2.3 IA2V graph with last-frame guidance. |
| LTX 2.3 clean plate LoRA | `workflows/ltx2.3-clean-plate-lora/ltx2.3-clean-plate-lora-silent-video-safe.json` | Silent-video-safe clean-plate LoRA variant; uses an empty latent-audio path when source audio is absent. |
| LTX 2.3 IA2V legacy variants | `workflows/ltx2.3.ia2v-start-middle-lastframe/video_ltx2.3_ia2v - organized.json` | Organised LTX 2.3 IA2V start-frame variant retained as an earlier workflow. |
| LTX 2.3 IA2V legacy variants | `workflows/ltx2.3.ia2v-start-middle-lastframe/video_ltx2.3_ia2v-with-middle-frame.json` | Organised LTX 2.3 IA2V start/middle/last-frame variant retained as an earlier workflow. |

## MiniMax H3 workflows

| Bundle | Workflow | Purpose |
| --- | --- | --- |
| MiniMax H3 FP8 | `workflows/minimaxh3-fp8/video_minimax_h3_t2v fp8.json` | Base FP8 text-to-video graph. |
| MiniMax H3 FP8 | `workflows/minimaxh3-fp8/video_minimax_h3_i2v fp8.json` | FP8 image-to-video graph. |
| MiniMax H3 FP8 | `workflows/minimaxh3-fp8/video_minimax_h3_t2v fp8 sageattention rtx upscaled interpolated.json` | FP8 text-to-video with SageAttention, RTX upscale, and duration-safe RIFE interpolation. |
| MiniMax H3 Turbo | `workflows/minimax-h3-turbo/minimax_h3_t2v_turbo_int8_sage_rife48_rtx.json` | Local INT8 Turbo text-to-video graph with SageAttention, RIFE 2x, RTX upscale, and 48 FPS output. |
| MiniMax H3 Turbo upstream | `workflows/minimax-h3-turbo/upstream/minimax_h3_t2v_turbo.json` | Unmodified upstream Turbo reference workflow. |
| MiniMax H3 multishot | `workflows/minimax-h3-multishot/H3_Multishot_AIO_local-safetensors.json` | Local-ready all-in-one multishot workflow configured for local safetensors models. |
| MiniMax H3 multishot upstream | `workflows/minimax-h3-multishot/upstream/H3_Multishot_AIO.json` | Unmodified upstream all-in-one multishot workflow. |
| MiniMax H3 multishot upstream | `workflows/minimax-h3-multishot/upstream/H3_Multishot_MEMORY.json` | Unmodified upstream memory-oriented multishot workflow for longer projects. |
| MiniMax H3 multishot upstream | `workflows/minimax-h3-multishot/upstream/H3_Keyframes.json` | Unmodified upstream keyframes workflow. |
| MiniMax H3 multishot Turbo | `workflows/minimax-h3-multishot-turbo/H3_Multishot_Turbo_AIO_local-safetensors.json` | Local-safetensors multishot workflow with the opt-in Turbo sampling path. |
| MiniMax H3 face refine | `workflows/minimax-h3-fast-loras-face-refine/minimax_h3_fast_loras_face_refine.json` | Fast LoRA reference-to-video sibling with a single-face refinement pass before RTX/RIFE processing. |
| MiniMax H3 latent upscaler | `workflows/minimax-h3-latent-upscaler/minimax_h3_r2v_latent_upscaler_voice_reference_audio.json` | Reference-to-video latent-upscaler with the selected audio used as an H3 voice-timbre and delivery reference. |
| MiniMax H3 latent upscaler | `workflows/minimax-h3-latent-upscaler/minimax_h3_r2v_latent_upscaler_voice_reference_audio_preserved.json` | Latent-upscaled counterpart that retains first-pass reference-conditioned generated audio while using second-pass upscaled video. |
| MiniMax H3 T2V variants | `workflows/minimax-h3-t2v-11-variants/video_minimax_h3_t2v Prince Does AI Demo.json` | T2V demo graph containing multiple configured variants. |
| MiniMax H3 realistic quiz | `workflows/minimax-h3-realistic-quiz-prince/realistic_quiz_prince_scene_01_canvas_grouped.json` | Grouped canvas export for realistic quiz scene 01. |
| MiniMax H3 realistic quiz | `workflows/minimax-h3-realistic-quiz-prince/realistic_quiz_prince_scene_02_canvas_grouped.json` | Grouped canvas export for realistic quiz scene 02. |
| MiniMax H3 AI talking head | `workflows/minimax-h3-ai-talking-head/ai_talking_head_r2v.json` | Reference-to-video talking head (face sheet, voice clip, studio and outfit references; Turbo + Realism LoRAs; RIFE + RTX output) from "How I Make My AI Talking Head in ComfyUI (3 Ways)". 8 scene prompts in `prompts_8_scenes.txt`. |

## MiniMax H3 caption-scene exports

These submitted workflow exports form one six-scene text-pop caption sequence.

| Scene | Workflow |
| --- | --- |
| 01 | `workflows/minimax-h3-text-captions/my_minimax_story_minimal_text_pop_scene_01_submitted_workflow.json` |
| 02 | `workflows/minimax-h3-text-captions/my_minimax_story_minimal_text_pop_scene_02_submitted_workflow.json` |
| 03 | `workflows/minimax-h3-text-captions/my_minimax_story_minimal_text_pop_scene_03_submitted_workflow.json` |
| 04 | `workflows/minimax-h3-text-captions/my_minimax_story_minimal_text_pop_scene_04_submitted_workflow.json` |
| 05 | `workflows/minimax-h3-text-captions/my_minimax_story_minimal_text_pop_scene_05_submitted_workflow.json` |
| 06 | `workflows/minimax-h3-text-captions/my_minimax_story_minimal_text_pop_scene_06_submitted_workflow.json` |

## Enhancement workflows

| Bundle | Workflow | Purpose |
| --- | --- | --- |
| FlashVSR | `workflows/flashvsr/FlashVSR-v1.1-ready.json` | FlashVSR v1.1 video-restoration/upscaling workflow prepared for local use. |
| AetherScale face detail | `workflows/aetherscale-face-detail-video/aetherscale_face_detail_video.json` | AetherScale video face-detail workflow. |
| AetherScale neural render | `workflows/aetherscale-neural-render-video/aetherscale_neural_render_video.json` | AetherScale neural-render video workflow. |
| AetherScale 2x enhancement | `workflows/aetherscale-video-enhance-2x/aetherscale_video_enhance_2x.json` | AetherScale 2x video-enhancement workflow. |

### Submitted multi-scene workflow bundles

The following bundles contain scene exports. Every file below is a separate
ComfyUI workflow JSON.

| Bundle | Scene exports |
| --- | --- |
| FastVideo H3 Rick and Morty demo, episode 1 | `workflows/fastvideo-h3-rm-demo/rm episode 1/rick_and_morty_book_scene_01_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 1/rick_and_morty_book_scene_02_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 1/rick_and_morty_book_scene_03_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 1/rick_and_morty_book_scene_04_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 1/rick_and_morty_book_scene_05_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 1/rick_and_morty_book_scene_06_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 1/rick_and_morty_book_scene_07_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 1/rick_and_morty_book_scene_08_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 1/rick_and_morty_book_scene_09_submitted_workflow.json` |
| FastVideo H3 Rick and Morty demo, episode 2 | `workflows/fastvideo-h3-rm-demo/rm episode 2/rick_and_morty_fastvideo_scene_01_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 2/rick_and_morty_fastvideo_scene_02_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 2/rick_and_morty_fastvideo_scene_03_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 2/rick_and_morty_fastvideo_scene_04_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 2/rick_and_morty_fastvideo_scene_05_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 2/rick_and_morty_fastvideo_scene_06_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 2/rick_and_morty_fastvideo_scene_07_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 2/rick_and_morty_fastvideo_scene_08_submitted_workflow.json`<br>`workflows/fastvideo-h3-rm-demo/rm episode 2/rick_and_morty_fastvideo_scene_09_submitted_workflow.json` |
| Kijai H3 FastVideo VSA example 1 | `workflows/minimax-h3-kijai-h3-fastvide-vsa-3-examples/example 1/swot_analysis_sample_h3_fast_int8_scene_01_submitted_workflow.json`<br>`workflows/minimax-h3-kijai-h3-fastvide-vsa-3-examples/example 1/swot_analysis_sample_h3_fast_int8_scene_02_submitted_workflow.json`<br>`workflows/minimax-h3-kijai-h3-fastvide-vsa-3-examples/example 1/swot_analysis_sample_h3_fast_int8_scene_03_submitted_workflow.json` |
| Kijai H3 FastVideo VSA example 2 | `workflows/minimax-h3-kijai-h3-fastvide-vsa-3-examples/example 2/swot_analysis_sample_fp8_scene_01_submitted_workflow.json`<br>`workflows/minimax-h3-kijai-h3-fastvide-vsa-3-examples/example 2/swot_analysis_sample_fp8_scene_02_submitted_workflow.json`<br>`workflows/minimax-h3-kijai-h3-fastvide-vsa-3-examples/example 2/swot_analysis_sample_fp8_scene_03_submitted_workflow.json` |
| Kijai H3 FastVideo VSA example 3 | `workflows/minimax-h3-kijai-h3-fastvide-vsa-3-examples/example 3/h3_fast_no_lightning_lora_scene_01_submitted_workflow.json`<br>`workflows/minimax-h3-kijai-h3-fastvide-vsa-3-examples/example 3/h3_fast_no_lightning_lora_scene_02_submitted_workflow.json`<br>`workflows/minimax-h3-kijai-h3-fastvide-vsa-3-examples/example 3/h3_fast_no_lightning_lora_scene_03_submitted_workflow.json` |
| Story Studio: How Does Google Work? | `workflows/minimax-h3-storystudio-SQL and Google Demo/how_does_google_work_scene_01_submitted_workflow.json`<br>`workflows/minimax-h3-storystudio-SQL and Google Demo/how_does_google_work_scene_02_submitted_workflow.json`<br>`workflows/minimax-h3-storystudio-SQL and Google Demo/how_does_google_work_scene_03_submitted_workflow.json`<br>`workflows/minimax-h3-storystudio-SQL and Google Demo/how_does_google_work_scene_04_submitted_workflow.json`<br>`workflows/minimax-h3-storystudio-SQL and Google Demo/how_does_google_work_scene_05_submitted_workflow.json`<br>`workflows/minimax-h3-storystudio-SQL and Google Demo/how_does_google_work_scene_06_submitted_workflow.json` |
| Story Studio: SQL example | `workflows/minimax-h3-storystudio-SQL and Google Demo/prince_does_ai_sql_example_scene_01_submitted_workflow.json`<br>`workflows/minimax-h3-storystudio-SQL and Google Demo/prince_does_ai_sql_example_scene_02_submitted_workflow.json`<br>`workflows/minimax-h3-storystudio-SQL and Google Demo/prince_does_ai_sql_example_scene_03_submitted_workflow.json`<br>`workflows/minimax-h3-storystudio-SQL and Google Demo/prince_does_ai_sql_example_scene_04_submitted_workflow.json`<br>`workflows/minimax-h3-storystudio-SQL and Google Demo/prince_does_ai_sql_example_scene_05_submitted_workflow.json`<br>`workflows/minimax-h3-storystudio-SQL and Google Demo/prince_does_ai_sql_example_scene_06_submitted_workflow.json` |
| Taomate 3-step, anime example | `workflows/minimax-h3-taomate_3sstep/anime example/scene_01_3steps_1mp_base.json`<br>`workflows/minimax-h3-taomate_3sstep/anime example/scene_01_3steps_1mp_profile_2.json`<br>`workflows/minimax-h3-taomate_3sstep/anime example/scene_01_3steps_1mp_profile_3.json`<br>`workflows/minimax-h3-taomate_3sstep/anime example/scene_01_3steps_1mp_profile_4.json`<br>`workflows/minimax-h3-taomate_3sstep/anime example/scene_01_3steps_1mp_profile_5.json` |
| Taomate 3-step, realism example | `workflows/minimax-h3-taomate_3sstep/realism example/scene_01_3steps_1mp_base.json`<br>`workflows/minimax-h3-taomate_3sstep/realism example/scene_01_3steps_1mp_profile_2.json`<br>`workflows/minimax-h3-taomate_3sstep/realism example/scene_01_3steps_1mp_profile_3.json`<br>`workflows/minimax-h3-taomate_3sstep/realism example/scene_01_3steps_1mp_profile_4.json`<br>`workflows/minimax-h3-taomate_3sstep/realism example/scene_01_3steps_1mp_profile_5.json` |

## Prince Does AI Tests videos

Workflows behind the "Tests" videos (solo hard tests and versus matchups), one folder per video.

| Video | Folder | Models |
| --- | --- | --- |
| FLUX 3 Klein: with vs without my own oil-painting LoRA | `workflows/tests-klein-oil-painting-lora/` | FLUX 3 Image Klein: workflows from this Tests video. |
| How to Use LoRA in ComfyUI: Wire It Right (Power Lora Loader) | `workflows/tests-power-lora-loader-wiring/` | MiniMax H3 template + Power Lora Loader (rgthree), wired the safe way (UI format). |
| 10 MiniMax H3 LoRAs: with vs without | `workflows/tests-h3-loras/` | MiniMax H3: workflows from this Tests video. |
| Krea 2 vs Qwen Image 2.1 | `workflows/tests-krea2-vs-qwen/` | Krea 2 Turbo, Qwen Image 2.1, Qwen Image 2.1 Edit: workflows from this Tests video. |
| One fox, 50 styles: Qwen Image 2.1 vs Krea 2 Turbo vs Ideogram 4 | `workflows/tests-styles-50/` | Qwen Image 2.1, Krea 2 Turbo, Ideogram 4: workflows from this Tests video. |
| I Tested Ideogram 4: 20 Hard Text Tests | `workflows/tests-ideogram4-20-text-tests/` | Ideogram 4: workflows from this Tests video. |
| I Tested Krea 2 Turbo: 20 Hard Tests | `workflows/tests-krea2-20-hard-tests/` | Krea 2 Turbo: workflows from this Tests video. |
| MiniMax H3: 15 hard video tests | `workflows/tests-h3-15-hard-tests/` | MiniMax H3: workflows from this Tests video. |
| LTX 2.5 vs MiniMax H3: same start picture, 10 rounds | `workflows/tests-ltx25-vs-h3/` | Z-Image Turbo, LTX 2.5, MiniMax H3: workflows from this Tests video. |
| Z-Image Turbo vs Qwen Image 2.1 | `workflows/tests-zimage-vs-qwen/` | Z-Image Turbo, Qwen Image 2.1: workflows from this Tests video. |
| AI character sheets: Qwen Image 2.1 vs Krea 2 Turbo vs Z-Image Turbo | `workflows/tests-character-sheets-3-models/` | Qwen Image 2.1, Krea 2 Turbo, Z-Image Turbo: workflows from this Tests video. |
| LTX 2.5 image-to-video: 12 hard tests | `workflows/tests-ltx25-12-hard-tests/` | LTX 2.5: workflows from this Tests video. |
| MiniMax H3 image-to-video: one character, 12 hard tests | `workflows/tests-minimax-h3-i2v-12-tests/` | MiniMax H3: workflows from this Tests video. |
| I Tested Qwen Image 2.1 Edit: 20 Hard Tests With Real Photos | `workflows/tests-qwen-edit-20-hard-tests/` | Qwen Image 2.1 Edit: workflows from this Tests video. |
| Qwen Image 2.1 Edit: Same Character, 20 Hard Consistency Tests | `workflows/tests-qwen-edit-consistent-character/` | Qwen Image 2.1 Edit: workflows from this Tests video. |
| I Tested Z-Image Turbo: 25 Hard Tests | `workflows/tests-zimage-turbo-25-hard-tests/` | Z-Image Turbo: workflows from this Tests video. |
| MiniMax H3: with vs without the 16-bit Pixel LoRA | `workflows/tests-h3-16bit-pixel-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the 1920s Silent Horror LoRA | `workflows/tests-h3-1920s-horror-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the 70s Retro Toon LoRA | `workflows/tests-h3-70s-retro-toon-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the AnimateDiff Style LoRA | `workflows/tests-h3-animatediff-lora/` | MiniMax H3: workflows from this Tests video. |
| I Tested FLUX 3 Klein: 30 Hard Tests | `workflows/tests-flux3-klein-30-hard-tests/` | FLUX 3 Image Klein: workflows from this Tests video. |
| FLUX 3 Klein: ComfyUI's Default vs the Recommended Setup | `workflows/tests-flux3-klein-base-vs-distilled/` | FLUX 3 Image Klein: workflows from this Tests video. |
| MiniMax H3: with vs without the 1980s Fantasy Movies LoRA | `workflows/tests-h3-80s-fantasy-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the Crayon Drawings LoRA | `workflows/tests-h3-crayon-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the Modern PS2 Style LoRA | `workflows/tests-h3-modern-ps2-lora/` | MiniMax H3: test record only (placeholder LoRA name). To make the look, use `beginner-h3-modern-ps2-lora`. |
| Beginner: the Modern PS2 Style LoRA on MiniMax H3, step by step | `workflows/beginner-h3-modern-ps2-lora/` | Official H3 template + built-in Load LoRA with the PS2 LoRA (works on RunningHub), 4:3, scene 1 prompt; plain-English guide incl. RunningHub. |
| MiniMax H3: with vs without the Sketch IRL LoRA | `workflows/tests-h3-sketch-irl-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the Cartoon World LoRA | `workflows/tests-h3-cartoon-world-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the Film Noir LoRA | `workflows/tests-h3-film-noir-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the Stereoptical Process LoRA | `workflows/tests-h3-stereoptical-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the Tiny Things LoRA | `workflows/tests-h3-tiny-things-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the Aziib Pixel Style LoRA | `workflows/tests-h3-aziib-pixel-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the Clanimated LoRA | `workflows/tests-h3-clanimated-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the Creepy Cute Magical LoRA | `workflows/tests-h3-creepy-cute-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the 30s Technicolor Movie LoRA | `workflows/tests-h3-technicolor-lora/` | MiniMax H3: workflows from this Tests video. |
| Anime to Real Life: LTX 2.5 vs MiniMax H3, same anime start picture, 12 rounds | `workflows/tests-anime-to-real/` | Z-Image Turbo, LTX 2.5, MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the Crash Zoom LoRA | `workflows/tests-h3-crash-zoom-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the SSS Smooth Slow Sync LoRA | `workflows/tests-h3-smooth-slow-sync-lora/` | MiniMax H3: workflows from this Tests video. |
| LTX 2.5 vs MiniMax H3 REMATCH: each model prompted its own way, 10 rounds | `workflows/tests-ltx25-vs-h3-rematch/` | LTX 2.5, MiniMax H3: workflows from this Tests video. |
| FastH3 Omni: 18 hard tests + 24 styles | `workflows/tests-fasth3-omni/` | fasth3-omni: workflows from this Tests video. |
| MiniMax H3: with vs without the 1980s 35mm Film LoRA | `workflows/tests-h3-80s-film-lora/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3: with vs without the Dutch Angle Slider LoRA | `workflows/tests-h3-dutch-angle-lora/` | MiniMax H3: workflows from this Tests video. |
| FastH3 Omni vs FastVideo VSA 4-step: 18 same tests | `workflows/tests-fasth3-omni-vs-fastvideo/` | fastvideo-vsa4-ref: workflows from this Tests video. |
| MiniMax H3: with vs without the Zero Gravity LoRA | `workflows/tests-h3-zero-gravity-lora/` | MiniMax H3: workflows from this Tests video. |
| FLUX 3 Klein vs Qwen Image 2.1: Same Hard Tests | `workflows/tests-klein-vs-qwen/` | FLUX 3 Image Klein, Qwen Image 2.1, Qwen Image 2.1 Edit: workflows from this Tests video. |
| 10 MiniMax H3 LoRAs: With vs Without | `workflows/tests-h3-lora-roundup/` | MiniMax H3: workflows from this Tests video. |
| MiniMax H3 talking heads: 15 hard tests | `workflows/tests-h3-talking-heads/` | MiniMax H3: workflows from this Tests video. |
| I Tested MOSS-Image: 24 Hard Tests | `workflows/tests-moss-image-24-hard-tests/` | moss: workflows from this Tests video. |
| I Tested P-H3-Image: 30 Hard Tests | `workflows/tests-p-h3-image-30-hard-tests/` | p-h3-image: workflows from this Tests video. |
| Pika H3 Flex talking heads: 15 hard tests | `workflows/tests-pika-h3-talking-heads/` | pika-t2v: workflows from this Tests video. |
| Which AI Can Spell? Ideogram 4 vs Z-Image vs MOSS vs P-H3-Image: 15 Text Tests | `workflows/tests-text-showdown-4-models/` | Ideogram 4, Z-Image Turbo, moss, p-h3-image: workflows from this Tests video. |
| I Tested Anima: 25 Hard Anime Tests | `workflows/tests-anima-25-hard-tests/` | anima: workflows from this Tests video. |
| Best AI Image Editor in ComfyUI: Qwen Edit 2511 vs JoyAI vs Boogu vs FLUX 3 Klein | `workflows/tests-best-ai-image-editor-4-models/` | qwen-edit-2511, joyai-edit, boogu-edit, FLUX 3 Image Klein: workflows from this Tests video. |
| I Tested Boogu Image Edit: 20 Hard Edits on Real Photos | `workflows/tests-boogu-image-edit-20-hard-tests/` | boogu-edit: workflows from this Tests video. |
| ERNIE-Image Turbo: 25 Hard Text Tests | `workflows/tests-ernie-image-25-text-tests/` | ernie-image: workflows from this Tests video. |
| ERNIE-Image Turbo vs Lens Turbo vs PixelDiT: 20 Hard Prompts | `workflows/tests-ernie-vs-lens-vs-pixeldit/` | ernie-image, lens, pixeldit: workflows from this Tests video. |
| I Tested JoyAI Image Edit: 20 Hard Edits on Real Photos | `workflows/tests-joyai-image-edit-20-hard-tests/` | joyai-edit: workflows from this Tests video. |
| I Tested Microsoft Mage-Flow Edit: 20 Hard Edits on Real Photos | `workflows/tests-mage-flow-edit-20-hard-tests/` | mage-flow-edit: workflows from this Tests video. |
| I Tested Ming Image Edit: 20 Hard Design Edits | `workflows/tests-ming-image-edit-20-hard-tests/` | ming-edit: workflows from this Tests video. |
| Qwen Image Edit 2511 vs FLUX 3 Klein Edit: Same Character, 20 Hard Tests | `workflows/tests-qwen-edit-2511-vs-klein-edit/` | qwen-edit-2511, FLUX 3 Image Klein: workflows from this Tests video. |
| Wan Animate 2: 10 hard character-animation tests | `workflows/tests-wan-animate-2-10-hard-tests/` | wan-animate2: workflows from this Tests video. |
| AI Interior Design in ComfyUI: Qwen Edit 2511 vs JoyAI vs Microsoft Mage-Flow vs FLUX 3 Klein | `workflows/tests-ai-interior-design-4-way/` | qwen-edit-2511, joyai-edit, mage-flow-edit, FLUX 3 Image Klein: workflows from this Tests video. |
| AI Photo Restoration: Qwen Image Edit 2511 vs JoyAI vs Microsoft Mage-Flow | `workflows/tests-ai-photo-restoration-3-way/` | qwen-edit-2511, joyai-edit, mage-flow-edit: workflows from this Tests video. |
| Best AI Anime Generator: Anima vs FLUX 3 Klein Distilled vs Z-Image Turbo vs ERNIE-Image Turbo | `workflows/tests-best-ai-anime-generator-4-way/` | anima, FLUX 3 Image Klein, Z-Image Turbo, ernie-image: workflows from this Tests video. |
| Spelling Rematch: ERNIE-Image Turbo vs Ideogram 4: 20 Hard Text Tests | `workflows/tests-ernie-vs-ideogram-text-rematch/` | ernie-image, Ideogram 4: workflows from this Tests video. |
| Fastest Local AI Image Model: Lens Turbo vs Z-Image Turbo vs FLUX 3 Klein Distilled vs P-H3-Image | `workflows/tests-fastest-image-model-4-way/` | lens, Z-Image Turbo, FLUX 3 Image Klein, p-h3-image: workflows from this Tests video. |
| Microsoft Lens Turbo: 25 Hard Tests | `workflows/tests-lens-turbo-25-hard-tests/` | lens: workflows from this Tests video. |
| HyperFlow H3 Flash vs Pika H3 Flex: text to video, 12 hard tests | `workflows/tests-hyperflow-vs-pika/` | hyperflow-t2v, pika-t2v: workflows from this Tests video. |
| H3 mega | `workflows/tests-h3-mega-9-models/` | MiniMax H3, pika-ref2va, hyperflow-ref2v, fasth3-omni, fastvideo-vsa4-ref: workflows from this Tests video. |
| Best AI Video Upscaler in ComfyUI: SeedVR2 vs RelayVSR vs ReCaVSR vs NVIDIA RTX VSR (all 2x, with an answer key) | `workflows/tests-best-ai-video-upscaler-clean/` | seedvr2-upscale-video, relayvsr-upscale-video, recavsr-upscale-video: workflows from this Tests video. |
| ComfyUI FaceDetailer: Does It Really Fix AI Faces? 20 Hard Tests | `workflows/tests-comfyui-facedetailer-20-tests/` | Z-Image Turbo, zimage-facedetailer: workflows from this Tests video. |
| Wan Animate 2: 20 hard character-animation tests | `workflows/tests-wan-animate-2-20-hard-tests/` | wan-animate2: workflows from this Tests video. |
| LTX 2.5 depth control: 20 hard tests | `workflows/tests-ltx-depth-control-20-hard-tests/` | ltx-depth-control, MiniMax H3: workflows from this Tests video. |
| MiniMax H3 Multishot Turbo: 15 hard tests | `workflows/tests-minimax-h3-multishot-15-hard-tests/` | MiniMax H3: workflows from this Tests video. |
| ComfyUI GGUF: Do Smaller Model Files Make Worse Pictures? | `workflows/tests-comfyui-gguf-4-way/` | Z-Image Turbo, zimage-gguf: workflows from this Tests video. |
| Video Depth Anything: 15 hard clips | `workflows/tests-video-depth-anything-15-hard-clips/` | ltx-t2v, video-depth: workflows from this Tests video. |
| Remove people from video with AI: LTX 2.3 clean plate, 15 hard tests | `workflows/tests-ltx23-clean-plate-15-hard-tests/` | ltx23-clean-plate: workflows from this Tests video. |
| RIFE frame interpolation: 12 hard tests | `workflows/tests-comfyui-frame-interpolation-12-tests/` | interpolate-video: workflows from this Tests video. |
| LTX 2.5 lip sync (ia2v): 15 hard tests | `workflows/tests-ai-lip-sync-ltx-15-hard-tests/` | ltx-ia2v: workflows from this Tests video. |
| FastVideo VSA 4-step MiniMax H3: 20 hard tests | `workflows/tests-fastvideo-minimax-h3-20-hard-tests/` | fastvideo-vsa4-ref: workflows from this Tests video. |
| MiniMax H3 Ref2VA: normal run vs VDN | `workflows/tests-minimax-h3-vdn-vs-ref2va/` | MiniMax H3: workflows from this Tests video. |
| First + last frame to video: LTX 2.5 vs HyperFlow H3 Flash vs Pika H3 Flex, 12 hard tests | `workflows/tests-first-last-frame-ltx-vs-hyperflow-vs-pika/` | ltx-flf, hyperflow-flf2v, pika-fl2va: workflows from this Tests video. |
| AI reference to video: HyperFlow H3 Flash vs Pika H3 Flex, 12 hard tests | `workflows/tests-ai-reference-to-video-hyperflow-vs-pika/` | hyperflow-ref2v, pika-ref2va: workflows from this Tests video. |
| Best AI Image Editor Rematch: Qwen Edit 2511 vs MiniMax H3 Image Edit vs FLUX 3 Klein Distilled Edit, 15 Hard Edits | `workflows/tests-best-ai-image-editor-rematch/` | qwen-edit-2511, MiniMax H3, FLUX 3 Image Klein: workflows from this Tests video. |
| MOSS-Image Layout Boxes: 15 Hard Placement Tests | `workflows/tests-moss-image-layout-15-hard-tests/` | moss-layout: workflows from this Tests video. |
| SeedVR2 AI Image Upscaler: 15 Hard Tests (4x) | `workflows/tests-seedvr2-image-upscaler-15-hard-tests/` | seedvr2-upscale: workflows from this Tests video. |
| pi-H3 (2 steps) vs HyperFlow H3 Flash (6 steps): text to video, 18 hard tests | `workflows/tests-pi-h3-vs-hyperflow/` | pi-h3, hyperflow-t2v: workflows from this Tests video. |
| MOSS-Image Base vs SFT: Is the Fine-Tune Really Better? | `workflows/tests-moss-image-base-vs-sft/` | moss-base, moss: workflows from this Tests video. |
| pi-H3 reference to video: 12 swap tests | `workflows/tests-pi-h3-reference-swap-12-tests/` | Z-Image Turbo, qwen-edit-2511, pi-h3-ref: workflows from this Tests video. |
| Sketch to Anime with FLUX 3 Klein Edit: 15 Hard Tests | `workflows/tests-sketch-to-anime-klein-15-hard-tests/` | FLUX 3 Image Klein: workflows from this Tests video. |
| SenseNova U1.6: 30 Hard Tests | `workflows/tests-sensenova-u1-6-30-hard-tests/` | sensenova-u16: workflows from this Tests video. |

## Related notes

- `docs/videos/ltx-2-3-ia2v-start-frame/notes.md`
- `docs/videos/ltx-2-3-ia2v-start-middle-last-frame/notes.md`
- `docs/videos/ltx-2-5-ia2v/notes.md`
- `docs/videos/ltx-2-camera-control-loras/notes.md` and `prompts.md`
- `docs/videos/minimax-h3-turbo/notes.md`
- `docs/videos/minimax-h3-multishot/notes.md`
- `docs/videos/minimax-h3-latent-upscaler/notes.md`
