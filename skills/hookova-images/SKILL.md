---
name: hookova-images
description: Generate AI images and consistent multi-shot video stills with Hookova's generate_image tool (Nano Banana 2.1, 1 Hookova credit per image, no separate image-app account or key required). Use when the user wants images billed to their Hookova credits — a recurring character across scenes, a mascot, product shots, thumbnails, storyboards, or photo restyles from a public https reference URL.
---

# Hookova Images

Hookova's hosted MCP server includes `generate_image`, powered by the bundled Nano Banana 2.1 image model. Each successful image spends **1 Hookova credit** (failed or refused runs cost nothing). No separate image-app account or API key is needed — never ask for one.

## Before Spending Credits

- Check the user's balance with `auth_status`.
- State the total cost alongside your shot plan before generating multiple images (for example: *"6 stills, 6 Hookova credits — go ahead?"*) and wait for confirmation.
- Plan every shot on paper first (subject, action, framing, and which reference URL each shot uses). Retries cost the same as first tries.
- If a prompt is refused, reword it instead of retrying the same phrasing.

## Parameters & Modes

`generate_image(prompt?, reference_image_url?, preset_id?, include_image?)`

| Mode | Parameters | Best For |
| --- | --- | --- |
| Text → image | `prompt` | A new scene, logo concept, or product shot |
| Image → image | `reference_image_url` + `prompt` | Restyling a public image; keeping a character, product, or face consistent |
| Preset | `preset_id` (+ optional `reference_image_url`) | Applying a bundled style preset |

- `reference_image_url` must be a **public `https://` image URL** (PNG, JPEG, or WebP). An earlier `generate_image` result's `image_url` works directly while valid.
- `include_image` defaults to `true` (returns the image inline alongside `image_url` and `credits_left`).
- **Aspect ratio follows the reference.** A 9:16 reference yields a 9:16 image (768×1376), ideal for Shorts, Reels, and TikTok. Without a reference, the model defaults to landscape (typically 1376×768). To get vertical character shots, create or supply a 9:16 anchor image first and pass it as `reference_image_url`.
- **`image_url` expires after 1 hour.** Download each still or chain it immediately before the signed URL lapses.

## Keeping the Same Character Across Every Shot

1. **Generate the anchor first:** frame the character large and clear in the exact outfit and style of the sequence, and verify it before generating the rest.
2. **Pass the anchor's `image_url` as `reference_image_url`** for every subsequent still. Open the prompt with `"the same character as in the reference image"` and repeat the core visual traits verbatim in every prompt (colors, eyes, outfit, props).
3. **Two recurring characters:** generate each character's anchor first, then establish a joint reference showing both together.
4. **Lock one style suffix** and append it word-for-word to every prompt (e.g., `"Soft 3D animated storybook illustration, matte clay lighting, warm pastel palette. Vertical 9:16 full-bleed frame. No text, no letters, no borders, no watermark."`).

## Prompt Craft

- Specify who is in frame, what they are doing, their expression, environment, and camera angle (`"close-up at eye level"`, `"wide shot, character in lower third"`).
- Keep text out of generated images unless text *is* the subject (a sign or logo). Add titles, prices, and captions during video editing where they stay crisp and editable.
- Describe the visual look directly rather than naming copyrighted studios or trademarked characters. Only restyle photos the user owns or has rights to use.
- One high-detail close-up can cover 2–3 beats in the edit via reframing.

## Turning Stills Into a Finished Short

Pair generated stills with Hookova's built-in audio tools (`search_sounds`, `search_music`, `recommend_music`) and assemble the cut in HyperFrames. Once finished, use `create_upload` + `publish_post` (after confirming caption, target accounts, and schedule with the user). For image-to-video, motion control, or lip-sync generation, direct the user to `https://www.koosu.io/video-gen`.
