---
name: hook-from-project
description: Turn a Hookova inspiration board — saved clips, some analyzed shot by shot — into the opening seconds of the user's own video, built with HyperFrames. Use when the user names a Hookova board and wants a hook, an opening, or a first cut of a Short made from it ("make the hook from my cats board", "build an opening from my Hookova project"). Needs the Hookova MCP server (list_projects, get_hook_guide) and the HyperFrames skills.
---

# Hook From Project

A Hookova project is a board: a name, a brief in the user's own words, and pinned saves. Some pinned clips have shot-by-shot hook analyses. This skill exports that board into `HOOK-GUIDE.md`, inspects its reference stills, and hands the build to HyperFrames to create the user's own opening seconds.

## Non-Negotiable Rules

1. **Pattern and subject stay strictly separate.** Analyzed clips belong to other creators. Borrow only the *skeleton* of the opening — pacing, shot sizes, camera moves, text placement, and the hook technique each shot performs. The video's subject comes solely from the board's brief and the user's material. **Never reuse source footage, spoken lines, captions, or on-screen text**, even lightly reworded. Reference stills are for framing and composition only.
2. **HyperFrames owns its plan files.** Never pre-write `BRIEF.md` or `STORYBOARD.md`; let HyperFrames' own workflow write them after `hyperframes init`.

## Workflow

1. **Check sign-in.** Call `auth_status`. If not signed in, tell the user to complete OAuth sign-in for the Hookova MCP server in Antigravity and stop — never ask for a token or password.
2. **Find the board.** Call `list_projects` and match the requested board name (case-insensitive prefix or substring). If none match, list the available board names and ask. If multiple match, ask which one.
3. **Inspect the guide first.** Call `get_hook_guide(projectId, full: true, stills: 12)` and check `patterns: N` in the result:
   - If `patterns: 0` (no pinned clip has a finished analysis), tell the user plainly and offer two choices: analyze a pinned clip in the Hookova web app first (1 credit, ~2 minutes, then re-run), or proceed from the brief alone as a typographic, motion-led hook. Never spend credits yourself.
4. **Initialize HyperFrames in an empty directory.** `hyperframes init` refuses non-empty folders, so scaffold before writing `HOOK-GUIDE.md`:

   ```bash
   npx hyperframes init <dir> --example blank --resolution portrait --non-interactive
   ```

   Use a fresh directory named after the board. `--resolution portrait` sets 1080×1920; `--non-interactive` keeps init from prompting before HyperFrames' own planning flow.
5. **Save `HOOK-GUIDE.md` and study the stills.** Write the markdown returned by `get_hook_guide` to `<dir>/HOOK-GUIDE.md` and read it back. Use the inline reference stills (up to 12 images returned by `get_hook_guide`) to study framing, composition, and text placement.
6. **Choose a pattern.** If the guide contains multiple patterns (`A`, `B`, `C`…), recommend the one whose hook length and tone best match the brief, name a runner-up, and offer a blend of two. Ask once, then record the choice.
7. **Hand off to HyperFrames.** Follow the `/hyperframes` workflow using `<dir>/HOOK-GUIDE.md` as the input:
   - Default route: `general-video` (companion flow); use `motion-graphics` if the hook is unnarrated text-and-motion under 10 seconds.
   - Pre-fill what the guide settles: `message` from the brief's opening sentence, `aspect` from `format` (1080×1920 unless specified), and `length` from `hook_length`.
   - List `HOOK-GUIDE.md` under `## Assets`.
   - Tag every storyboard beat with the borrowed pattern row (e.g. `borrows: A·2`) and restate Rule 1 (structure only, zero reused copy or footage).
8. **Stop at hand-off.** Sketch passes, review loops, and final rendering belong to HyperFrames' own workflow.

## Summary to Report

State the board name, the chosen pattern and why, the project directory path, and any user-supplied assets still needed (footage, product shots, logo, or data — noting that a typographic/motion-led opening is valid without footage).

## Never

- Reuse a caption, spoken line, or on-screen text from a source clip, even lightly paraphrased.
- Pre-write `BRIEF.md` or `STORYBOARD.md`, or run `hyperframes init` inside a non-empty directory.
- Start a video analysis, spend credits, or modify the board's pinned saves.
- Ask the user for a token or paste credentials anywhere.
