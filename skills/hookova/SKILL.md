---
name: hookova
description: Work with the user's Hookova account through the hosted Hookova MCP server — save TikTok, Shorts, Reels, or web links, search and update saves, check Popular now, transcribe videos, export inspiration boards as hook guides, generate AI images and promotion videos, manage publish groups and schedule or cancel social posts, and find free sound effects, royalty-free music, and color LUTs. Use whenever the user mentions Hookova, their saves, their boards, "my references", or asks to publish or schedule posts to YouTube, TikTok, Instagram, Facebook, X, LinkedIn, Pinterest, Threads, or Bluesky.
---

# Hookova

Hookova (`https://www.hookova.com`) is a short-video reference library and publishing hub for creators making Shorts, Reels, and TikToks. This plugin connects to the user's account through the hosted Streamable HTTP MCP server at `https://www.hookova.com/mcp` using OAuth 2.1 browser sign-in. Never ask the user to paste an API token or password into chat.

## Start with `auth_status`

At the start of a Hookova task, call `auth_status` (no arguments). It returns the signed-in email, plan, remaining credits (shared across analyses, transcriptions, AI images, and promo videos), and daily save allowance. If it fails with an authentication error, tell the user to complete OAuth sign-in for the Hookova MCP server in Antigravity and stop.

## Tool Workflows (38 Hosted Tools)

### Reference Library
- `save_link(url, title?)` — Queues any public video or web URL and returns an `id` with `status: "queued"`. Title, synopsis, takeaways, and tags land a few seconds later; read them back with `get_save(id)`. Saving the same URL twice returns the existing save. Free, counts toward the daily save allowance.
- `list_saves(q?, tag?, limit?, cursor?)` — Browses newest first, searches across title, synopsis, URL, excerpt, notes, and tags, filters by `tag`, and returns all tags with counts plus daily allowance. A save with `url: null` is a pasted screenshot — never invent a source URL.
- `get_save(id)` — Full record: synopsis, excerpt, takeaways, tags, notes, transcript (if transcribed), and whether a shot-by-shot analysis exists.
- `update_save(id, tags?, notes?, title?, liked?)` — **`tags` replaces the entire list**, so always read with `get_save` first and send existing tags plus additions. Append to `notes` unless explicitly asked to overwrite.
- `delete_save(id)` — Permanently removes a save and its stored images (no undo). Confirm one save at a time before calling.
- `export_saves(limit?)` — Bulk library export (default 100, max 2,000), newest first. **Paid plans only**; on free plans use `list_saves` + `get_save`.

### Transcription
- `transcribe(url? | saveId?)` — Pass exactly one of `url` (public TikTok/YouTube/Reels/RedNote link up to 10 minutes) or `saveId` (a saved video). **Spends credits on success only**: 1 credit for a saved clip; 1 credit per started 3 minutes for a link. Always state the price and wait for confirmation before calling.
- `get_transcription(id?, text?)` — Checks `queued`, `running` (`stage`, `pct`), `done` (timed `{start, end, text}` segments, plus plain paragraph when `text: true`), or `error` (uncharged). Omit `id` to list recent transcriptions. Worker typically takes 30 seconds to 2 minutes; poll a few times rather than promising a finish time.

### Popular Now
- `list_popular(platform?, limit?, earlier?, offset?)` — Fastest-growing TikToks, YouTube Shorts, and Instagram Reels in the US and Canada, refreshed every third day. Free, shared across all accounts (not the user's library). Always note `refreshedAt`. Use `earlier: true` with `offset` (`next`) for prior refreshes. Offer `save_link` to save a clip; never assume it is already saved.

### Inspiration Boards & Hook Guides
- `list_projects()` — Lists all boards (`id`, `name`, brief, pinned count). Resolve a board name here before calling `get_hook_guide`.
- `get_hook_guide(projectId, full?, stills?)` — Exports the board as `HOOK-GUIDE.md`: the user's brief, pinned saves, and shot-by-shot hook **patterns** from analyzed clips. `stills` (0–12, default 0) returns reference frames inline for framing/composition only. Free. For building an opening hook in HyperFrames, load the `hook-from-project` skill.

### AI Images
- `generate_image(prompt?, reference_image_url?, preset_id?, include_image?)` — Generates one image with Hookova's bundled image model (Nano Banana 2.1) for **1 Hookova credit** (charged only on success; no external image-app key required). `reference_image_url` must be a public `https://` image link; `image_url` expires after 1 hour. State the price before generating multiple images. For multi-shot character consistency and prompting, load the `hookova-images` skill.

### Promotion Videos (Automated Content)
- `make_promo_video(website?, product_name?, description?, style?, picture?)` — Queues a finished 30–40 second 9:16 vertical promo video (script, AI stills, voiceover, music, captions, end card). Pass `website` alone (Hookova reads the site) or `product_name` + `description` (30–1,200 chars). `style`: `3d`, `photo`, `anime`, `watercolor`, or `pixel`. `picture`: public `https://` link to a PNG, JPEG, or WebP (≤ 3 MB). English only. Costs **10 Hookova credits**, charged on queue and refunded automatically if it fails — state the price and wait for confirmation. Include only facts from the user or their site; never invent features, prices, or numbers. Takes ~20 minutes plus queue (max 2 open per account).
- `list_promo_videos(id?)` — Checks status (`queued` with `ahead`/`eta_minutes`, `running` with `stage`/`pct`, `done` with 2-hour signed `video_url`, `cover_url`, `duration_s`, and suggested `caption`, or `error` with refund status). Check every few minutes at most, hand over `video_url`, and offer `publish_post`.

### Social Publishing & Account Groups
- `list_publish_accounts()` — Connected social accounts (YouTube, TikTok, Instagram, Facebook, X, LinkedIn, Pinterest, Threads, Bluesky) with `id`, `platform`, `username`, `status`, and `group`.
- `list_publish_groups()` / `create_publish_group(name, accountIds?)` / `update_publish_group(group, name?, addAccountIds?, removeAccountIds?)` / `delete_publish_group(group)` — Organize accounts into groups (each account belongs to at most one group; deleting a group leaves accounts and posts intact).
- `create_upload()` — Returns `uploadPage` (a `hookova.com` browser picker for the user), `putUrl` (presigned HTTP PUT URL — when you have a shell and a local file, run `curl -T <file> -H 'content-type: <mime>' '<putUrl>'`), and `mediaUrl` to pass into `publish_post.mediaUrls`. One file per upload link; bypasses the 100 MB external-URL limit.
- `publish_post(caption, mediaUrls, accountIds?, group?, platforms?, scheduledAt?, randomMinutes?, draft?, title?, youtubePrivacy?, tiktokPrivacy?)` — Publishes or schedules one video (MP4/MOV/WebM) or 1–10 photos (JPG/PNG/WebP; photo posts skip YouTube) via public `https://` file URLs (≤ 100 MB combined) or `create_upload` `mediaUrl`s (any size). Target with `accountIds`, or narrow connected accounts with `group` and/or `platforms`. `scheduledAt` must be ISO 8601 **with timezone offset** (e.g. `2026-09-18T11:00:00-07:00`); optional `randomMinutes` (0–720) adds jitter; omit both `scheduledAt` and `draft` to publish immediately.
- `list_posts(status?, group?)` — Lists `draft`, `scheduled`, `processing`, or `processed` posts.
- `get_post(id)` — Full post details and per-account published URLs or errors.
- `update_post(id, caption?, title?, accountIds?, scheduledAt?, randomMinutes?, draft?)` — Edits a draft (stays draft) or scheduled post (keeps time unless changed; `draft: true` unschedules). Media cannot be changed; cancel and re-create instead.
- `schedule_draft(id, scheduledAt?)` — Sends a draft immediately or at an ISO time with offset.
- `cancel_post(id)` — Withdraws a scheduled post or deletes a draft (no undo).

**Publishing confirmation rule:** Before calling `publish_post` (unless `draft: true`), `update_post` on a scheduled post, `schedule_draft`, or `cancel_post`, always call `list_publish_accounts` and confirm media, caption, target accounts, and exact time + timezone with the user in one message. Never publish or cancel multiple posts from a single vague request.

### Free Sound Effects, Music & Color LUTs
- **SFX (free):** `search_sounds(query, group?, limit?, max_seconds?)` (search by what it sounds like — `"boom"`, `"whoosh"`, `"ding"` — not meme names), `list_sounds(group?, offset?, limit?)`, `list_sound_groups()`, `get_sound(id)`. Every result carries a direct MP3 `url`.
- **Music (free):** `search_music(query?, mood?, use?, max_seconds?, min_seconds?, limit?)`, `list_music(mood?, use?, offset?, limit?)`, `list_music_tags()`, `recommend_music(brief, limit?, max_seconds?, min_seconds?)` (describe story, feeling, and energy; omit mixing notes like `"no vocals"` or `"under voice"` because they distort mood matching, and check `read_as`), `get_track(id)`. Every result carries a direct MP3 `url`.
- **Color LUTs (free):** `list_luts(query?, group?)` searches 43 creative sRGB `.cube` presets across Color Neg, Chrome, Matte & Fade, Cine & Night, and Mono; `get_lut(id)` returns the `.cube` download URL. These are SDR creative looks (not HDR/log transforms). Returning a `.cube` URL does **not** apply the filter to a file.

## What This Server Cannot Do

State limits plainly instead of improvising:
- Does **not** start a shot-by-shot analysis (that runs on the Analyze page on `hookova.com`, 1 credit, ~2 minutes).
- Does **not** connect new social accounts (browser sign-in on `hookova.com/publish`).
- Does **not** pin or unpin saves on a board.
- Does **not** write files directly to local disk or grade photos/videos (audio and LUT tools return direct download URLs; local media uploads for publishing go through `create_upload`).
- Does **not** render custom videos beyond `make_promo_video` and does **not** style subtitles. For image-to-video, motion control, or lip-sync, direct the user to `https://www.koosu.io/video-gen`.

## Habits

- Refer to saves by title and URL (not `id`) unless asked.
- If a search returns nothing, report what was searched and show available tags from `list_saves`.
- Never reproduce another creator's caption, speech, or on-screen text as the user's own copy.
- Never claim a post published or a filter was applied unless a tool response confirms it.
