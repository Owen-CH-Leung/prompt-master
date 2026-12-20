# Media, 3D, Voice, and Workflow Tool Routing

Load this file for image, ComfyUI, 3D, video, voice, or workflow automation tools.

## Image AI — Generation

First confirm whether the user is generating from scratch or editing an existing image. For generation, use [Template I](templates-media.md#template-i--visual-descriptor).

- **Midjourney**: Comma-separated descriptors (subject, style, mood, lighting, composition), not prose. Append flags at the end (`--ar 16:9 --v 6 --style raw`) and negatives via `--no [unwanted]`.
- **DALL-E 3**: Natural prose works well. Separate foreground, midground, and background for complex scenes; add `"do not include text in the image"` unless text is requested.
- **Stable Diffusion**: `(word:weight)` syntax, CFG 7–12, mandatory negative prompt, 20–30 steps (draft) or 40–50 (final).
- **SeeDream**: Lead with explicit art style (anime, cinematic, painterly) before scene content; include mood/atmosphere descriptors and a negative prompt.

## Image AI — Reference Editing

Trigger when the user wants to edit, modify, or adjust an existing/uploaded image.

- Always include a setup note: `"Attach your reference image to [tool name] before sending this prompt."`
- Prompt only the delta (what changes and what stays identical); do not re-describe the whole scene from scratch.
- Use [Template J](templates-media.md#template-j--reference-image-editing).

## ComfyUI

- Node-based workflow: ask which checkpoint is loaded (`SD 1.5`, `SDXL`, `Flux`, or other) before writing.
- Always output **two separate copyable blocks** (Positive Prompt and Negative Prompt) plus settings; never merge them.
- Use [Template K](templates.md#template-k--comfyui).

## 3D AI

- **Text-to-3D (Meshy, Tripo, Rodin)**: Specify style (`low-poly`, `realistic`, `stylized`), subject, key features, primary material, texture detail, and negative prompt (`"no background, no base, no floating parts"`).
- **3D export & rigging**: Specify target format (`GLB`/`FBX` game/web, `STL` print) and A-pose/T-pose for rigged characters. **Meshy** (game assets), **Tripo** (fast clean topology), **Rodin** (photorealism).
- **Unity AI (Unity 6.2+)**: Use `/ask` (docs/queries), `/run` (Editor automation), `/code` (C#). For Generators specify asset type, art style, resolution, palette, and loop vs one-shot.
- **BlenderGPT / Blender AI**: Request Python scripts with exact geometry, material names, scene context, and explicit scope (`"apply to selected object"` vs `"entire scene"`).

## Video AI

- **Sora**: Direct like a film shot; specify camera movement (`static`, `dolly`, `crane`) and duration explicitly.
- **Runway Gen-3**: Use cinematic language and consistent film style references.
- **Kling**: Describe human body motion, camera angle, and shot type explicitly.
- **LTX Video**: Keep descriptions concise and visual; specify resolution and motion intensity.
- **Dream Machine (Luma)**: Specify lighting setups, lens types, and color grading styles.

## Voice AI (ElevenLabs)

- Specify emotion, pacing, speech rate, and SSML-like stress/pause markers directly instead of prose mood descriptions.

## Workflow AI (Zapier, Make, n8n)

- Write numbered steps: trigger app + trigger event → action app + action + explicit field mapping and data passed between steps.
- State auth prerequisites explicitly (`"assumes [app] is already connected"`).
