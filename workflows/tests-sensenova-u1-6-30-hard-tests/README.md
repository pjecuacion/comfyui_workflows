# SenseNova U1.6: 30 Hard Tests

Workflows from the Prince Does AI video "SenseNova U1.6: 30 Hard Tests" (YouTube: [Prince Does AI](https://www.youtube.com/@princedoesai)). Everything ran locally in ComfyUI on one RTX 5090.

## How to use

Drag a `.json` file onto ComfyUI. These are API-format exports: ComfyUI lays the nodes out for you. Put the models below in the matching `ComfyUI/models/` folders first.

## Workflows

| File | Model | Settings used in the video |
| --- | --- | --- |
| `image_sensenova_u16.json` | sensenova-u16 | seed 20261214, aspect 16:9, megapixels 4 |

## Models you need

- `sensenova_u1.6_8b_mot_int8_convrot.safetensors`
- `sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors`
- `qwen3.5_9b_qwen_image_2.1_pe_t2i.int8_convrot.safetensors`

## Nodes used

Missing ones: ComfyUI-Manager > Install Missing Custom Nodes.

`CLIPLoader`, `CLIPTextEncode`, `CheckpointLoaderSimple`, `ComfyMathExpression`, `ComfySwitchNode`, `CreateList`, `EmptyHiDreamO1LatentImage`, `EndLoop`, `GetItemFromList`, `HiDreamO1ReferenceImages`, `KSampler`, `LoraLoaderModelOnly`, `PreviewAny`, `PrimitiveBoolean`, `PrimitiveFloat`, `PrimitiveInt`, `PrimitiveStringMultiline`, `ResolutionSelector`, `SaveImage`, `SenseNovaConditioning`, `SenseNovaInterleaveDecode`, `StartLoop`, `TextGenerateV2`, `VAEDecode`

## Licences

Each model has its own licence. Check its page before any commercial use.

- Model licence: apache-2.0

Results depend on seed, settings and hardware: yours can differ. Prompts are in the video.
