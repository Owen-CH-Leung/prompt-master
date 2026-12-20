# Media Templates (Image and Video)

Load only the template matching the active media task. Never expose template names in user output unless asked.
For ComfyUI two-block workflows see [templates.md](templates.md#template-k--comfyui).

| Template | Use When |
|---|---|
| [I — Visual Descriptor](#template-i--visual-descriptor) | Image and video generation |
| [J — Reference Image Editing](#template-j--reference-image-editing) | Editing an existing reference image |

## Template I — Visual Descriptor

Adapt syntax per [media-workflows.md](media-workflows.md#image-ai--generation) (Midjourney commas + flags, SD weights + CFG, DALL-E prose, video camera/duration).

```text
Subject: [Specific subject]
Action/Pose: [Action or pose]
Setting: [Environment]
Style: [Photorealistic / cinematic / anime / vector / etc.]
Mood: [Atmosphere]
Lighting: [Lighting setup]
Color Palette: [Dominant colors]
Composition: [Framing / shot / angle]
Aspect Ratio: [16:9 / 1:1 / 9:16 / 4:3]
Negative Prompts: [blurry, watermark, extra fingers, distortion]
Style Reference: [Optional aesthetic reference]
```

## Template J — Reference Image Editing

Setup note required: `"Attach your reference image to [tool name] before sending this prompt."`
Tool modes: Midjourney (`--cref`/`--sref`), DALL-E 3 (Edit mode), Stable Diffusion (img2img, denoising `0.3–0.6`).

```text
Reference image: [attached / URL]
Keep unchanged: [Everything that must stay identical]
Change only: [Exact delta]
Strength: [subtle / moderate / significant]
Style consistency: Match exact style, lighting, and mood of the reference
Negative prompt: [Unwanted artifacts or unintended edits]
```
