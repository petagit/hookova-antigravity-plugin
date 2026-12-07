# Hookova for Antigravity

Your short-video reference library, inspiration boards, hook guides, and publishing queue — right inside Antigravity.

[Hookova](https://www.hookova.com) is where creators making Shorts, Reels, and TikToks save clips they want to study, analyze openings shot by shot, organize references into inspiration boards, and schedule finished posts across connected social accounts. This plugin connects your Hookova account via the hosted MCP server (`https://www.hookova.com/mcp`) with OAuth 2.1 browser sign-in.

## What's Included

### Hosted MCP Server (`https://www.hookova.com/mcp`) — 38 Tools

- **Account (1):** `auth_status`
- **Reference Library (6):** `save_link`, `list_saves`, `get_save`, `update_save`, `delete_save`, `export_saves`
- **Transcription (2):** `transcribe`, `get_transcription`
- **Popular Now (1):** `list_popular` (fastest-growing TikToks, Shorts, and Reels in the US & Canada, refreshed every 3 days)
- **Inspiration Projects & Hook Guides (2):** `list_projects`, `get_hook_guide`
- **AI Images (1):** `generate_image` (bundled Nano Banana 2.1 model, 1 Hookova credit per image)
- **Automated Promotion Videos (2):** `make_promo_video` (10 credits, auto-refunded on failure), `list_promo_videos`
- **Social Publishing & Groups (12):** `list_publish_accounts`, `list_publish_groups`, `create_publish_group`, `update_publish_group`, `delete_publish_group`, `create_upload`, `publish_post`, `list_posts`, `get_post`, `update_post`, `schedule_draft`, `cancel_post`
- **Free Sound Effects (4):** `search_sounds`, `list_sounds`, `list_sound_groups`, `get_sound` (~1,000 short MP3s, direct download URLs)
- **Royalty-Free Music (5):** `search_music`, `list_music`, `list_music_tags`, `recommend_music`, `get_track` (1,442 Kevin MacLeod tracks, direct download URLs)
- **Free Color LUTs (2):** `list_luts`, `get_lut` (43 sRGB `.cube` creative color looks, direct download URLs)

### Skills (3)

- **`hookova`** — Full workflow guide across saves, Popular now, transcription, boards, promo videos, social publishing, and free SFX/music/LUT libraries, with credit-cost and publish confirmation safeguards.
- **`hook-from-project`** — Exports a Hookova board as `HOOK-GUIDE.md` with inline reference stills and hands the opening-hook build to HyperFrames while keeping borrowed structure strictly separate from original content.
- **`hookova-images`** — Generates consistent multi-shot character/product stills and restyles with Hookova's `generate_image` tool (1 Hookova credit per image, no separate image-app key needed).

## Install

Install directly from GitHub with the Antigravity CLI:

```bash
agy plugin install https://github.com/petagit/hookova-antigravity-plugin
```

## Authentication

Sign in uses **OAuth 2.1** with dynamic client registration and PKCE directly in your browser (Google-linked accounts work out of the box; no API keys or passwords are stored in this plugin or pasted into chat). Antigravity prompts you to authenticate when you first use a Hookova tool. You can revoke access anytime at **Settings → MCP server** on [hookova.com](https://www.hookova.com).

## Example Prompts

- *"Search my Hookova saves and summarize the strongest hooks for my next Short."*
- *"Export the hook guide from my Hookova board and start a HyperFrames opening."*
- *"List my connected Hookova publishing accounts and what is scheduled this week."*
- *"Recommend upbeat royalty-free background music and whoosh SFX for a 30-second app demo."*
- *"Transcribe this YouTube Short and save it to my Hookova library under Ideas."*

## Data & Scope

- This plugin communicates exclusively with `https://www.hookova.com/mcp` using short-lived OAuth access tokens (1 hour, rotated via refresh tokens) governed by Hookova's [Privacy Policy](https://www.hookova.com/legal/privacy) and [Terms](https://www.hookova.com/legal/terms).
- Shot-by-shot video analysis and connecting new social accounts happen in the Hookova web app (`https://www.hookova.com`).
- Because the hosted server has no direct access to your local disk, audio and LUT tools return direct download URLs, and local media uploads for publishing go through `create_upload` (a browser upload page or presigned PUT URL).

## Support

- Documentation: <https://www.hookova.com/guides/mcp-server>
- Developers: <https://www.hookova.com/guides/developers>
- Support: <https://www.hookova.com/support> · `hookovasupport@gmail.com`

MIT licensed.
