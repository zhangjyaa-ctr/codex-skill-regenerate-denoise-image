---
name: regenerate-denoise-image
description: Regenerate noisy images as clean low-noise new images without modifying the original file. Use when the user asks to denoise, reduce grain, clean dark-area noise, improve noisy shadows, or says not to edit the source image directly but to create a newly generated version from an attached or local reference image.
---

# Regenerate Denoise Image

## Purpose

Use this skill to turn a noisy reference image into a newly generated, cleaner image. The guiding rule is non-destructive regeneration: do not overwrite, filter, or directly retouch the original image unless the user explicitly changes this rule.

## Workflow

1. Treat the provided image as the visual reference for a new generation, not as a file to modify in place.
2. If the image is local, inspect it first with the image viewing tool so the generation tool can use it as context.
3. Use the image generation/editing tool in reference-guided generation mode. If the system image generation skill is available, follow its tool-level workflow and save-path rules.
4. Preserve the important visual invariants from the reference:
   - scene and subject identity
   - overall crop, orientation, and composition
   - main objects and their approximate positions
   - person pose, clothing, and held objects when present
   - lighting direction, color palette, and intended mood
   - any required in-image UI or text, as close as the generator can render it
5. Make the noise-reduction goal explicit:
   - strongly reduce grain, speckles, chroma noise, and muddy patches
   - prioritize dark areas, shadows, undercarriage/occluded regions, black panels, night backgrounds, and other low-light regions
   - preserve realistic fine detail, edges, material texture, and natural contrast
   - avoid waxy smoothing, plastic skin, blur, posterization, and loss of texture
6. Generate a new image and present it inline with its saved path.
7. Do not delete or overwrite the original image. If a destination is needed, save the result as a new file with a descriptive versioned name.

## Prompt Pattern

Use a concise structured prompt like:

```text
Use case: photorealistic-natural
Asset type: regenerated denoised image
Primary request: Regenerate the provided image as a clean, low-noise version rather than directly modifying the original pixels.
Input images: Image 1 is the visual reference for composition, subject placement, colors, lighting, and scene details.
Style/medium: high-resolution photorealistic image with natural detail.
Composition/framing: preserve the same orientation, crop, and approximate placement of the main subjects and objects.
Lighting/mood: preserve the reference lighting while making shadows and dark areas clean and smooth.
Constraints: Create a newly regenerated image. Strongly reduce grain/noise, especially in dark areas, while preserving fine edges, realistic texture, and coherent details.
Avoid: visible noise speckles, muddy dark patches, posterization, heavy blur, waxy over-smoothing, distorted hands/faces/objects, extra text, watermarks, and unrelated changes.
```

## Text And UI Overlays

If the reference contains visible text or UI elements, name the required text verbatim in the prompt and ask to keep it as close as possible. Expect generation tools to be imperfect with exact text; if exact typography or text fidelity is mission-critical, tell the user that a second deterministic compositing pass may be needed.

## User Preference

For this user, when they provide an image for denoising, default to this rule automatically: do not modify the original image; regenerate a new cleaner version from the reference.
