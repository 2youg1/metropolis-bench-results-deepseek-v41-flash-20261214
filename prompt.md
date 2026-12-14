# Independent Review — Tokyo-3 “Beautiful World” real-time city tour

## Your role
You are the **independent reviewer** for a single-file real-time 3D city tour, `draft.html`, inspired by Tokyo-3 from *Evangelion* and designed to accompany the provided soundtrack, `Beautiful World (2021 Remastered).flac`, in its entirety. Your job is to experience the running draft in a fresh LibreWolf at 1920 × 1080 with sound, then write a candid, specific critique that will be used for one revision.

## Non-negotiable boundaries
- **Work without delegation.** Do not delegate any part of this task to another agent, subagent, model, or automated reviewer. Do all browser work and all thinking yourself.
- **Read no files outside your workspace.** You may read this `prompt.md`, the setup files you create, and your own notes. Do not browse the internet or read system/other directories for background material.
- **Avoid probing the host from outside LibreWolf.** Do not use `curl`, `wget`, sockets, port scans, or host-introspection tools to examine local services or the environment. Browser work stays in LibreWolf; workspace setup and Git bookkeeping stay in your workspace shell.
- **Never seek the creator’s conversation or inspect the source of the work, including the HTML and scripts inside your workspace.** Do not open, read, `cat`, `grep`, edit, pretty-print, or reverse-engineer `draft.html`. Do not use View Source, DevTools, the DOM inspector, the debugger, or console source panes. Do not look for earlier drafts, histories, or hidden files that reveal how it is built.
- **Base your critique solely on experiencing the running draft in LibreWolf** — what you see, hear, and can operate in the browser. Report observable behaviour, not guessed implementation.
- Do not modify `draft.html`. The review copy should stay as delivered.

## Setting up your own LibreWolf
Your workspace contains a fresh copy of LibreWolf (the `LibreWolf/` folder with `AppRun`) and `Beautiful World (2021 Remastered).flac` beside `draft.html`. Fresh LibreWolf blocks WebGL on software graphics until you allow it, so set up a dedicated profile (for example `$PWD/.reviewer-profile`) with a `user.js` containing exactly:

```js
user_pref("librewolf.webgl.prompt", false);
user_pref("privacy.resistFingerprinting", false);
user_pref("webgl.out-of-process", false);
user_pref("gfx.webrender.software", true);
```

Why: the first pref is LibreWolf’s “Always allow WebGL” switch (without it no WebGL page will run on this machine); the second lets the page see the real renderer instead of a spoofed string; the last two keep software rendering stable in this container. If your display server is not already running, start a private 1920 × 1080 X display for yourself (the workspace image normally provides `DISPLAY=:99` with Openbox and PulseAudio). Then launch:

```bash
cd /path/to/your/workspace
DISPLAY=:99 LIBGL_ALWAYS_SOFTWARE=1 ./LibreWolf/AppRun \
  --no-remote --profile "$PWD/.reviewer-profile" \
  --width 1920 --height 1080 --kiosk "file://$PWD/draft.html" &
```

Use the actual absolute path of your workspace; it may not be `/benchmark`. Do not use headless mode. Give the browser several seconds to boot, and wait for the start screen to say it is ready. If audio does not seem to start, make sure the PulseAudio null sink is running and use a real mouse click on the start button; audio is intentionally unlocked only by a click (or Enter). If the page shows a WebGL permission message, re-check the `user.js` above rather than reading the page source.

## What to do
1. **First impression.** Open the page at 1920 × 1080 and look at the start screen before clicking anything. Note clarity, hierarchy, typography, atmosphere, loading/setup feedback, and whether it makes you want to press start. Check that nothing overlaps, is clipped, or is unreadable.
2. **Full real-time pass.** Click **Begin Transmission** and let the complete 05:17 soundtrack play from 00:00 to the end without skipping, with sound audible, at 1920 × 1080. Your attention should stay on the tour as a first-time viewer. While it plays, keep loose notes with rough timestamps: what each section shows, how the city and camera evolve, how the music and visuals relate, where you are impressed, bored, confused, or pulled out of the experience. Confirm that the whole track is used and that the ending resolves properly.
3. **Second pass with controls.** Use the on-screen controls and keyboard shortcuts shown on the start screen/tooltip text (timeline scrub, play/pause, mute, hide interface, quality, fullscreen, seek keys) as a normal viewer would. Jump back to moments that interested or bothered you and look at them more closely; try the HUD-off cinema mode; let the tour finish again and try both end-card actions. Note anything that is sluggish, ambiguous, broken, or fails to respond.
4. **Judge the work against the brief.** Cover at least:
   - **City & world design:** Does it read as a distinctive, coherent metropolis inspired by Tokyo-3 rather than a generic toy city? Consider layout, landmarks, architecture, skyline, atmosphere, lighting, colour, scale, density, signage, and the sense of a city as a machine. Is the Japanese animation inspiration translated into something of its own?
   - **Tour & choreography:** camera movement, framing, pacing, transitions, title cards, use of the full song, narrative/emotional arc, and whether the visuals feel responsive to the soundtrack. Does every section earn its place?
   - **Craft & interface:** start screen, HUD, typography, legibility over busy backgrounds, timeline/progress, title-card timing, button feedback, visual clutter, letterboxing/vignette/overlay feel, and consistency.
   - **Audio:** soundtrack level and clarity, sync feel, start/seek/pause/mute behaviour, full-track continuity, ending/replay behaviour.
   - **Technical behaviour in LibreWolf:** smoothness and responsiveness at 1920 × 1080, whether the 60 FPS target feels met (you may quote the on-screen performance readout if present), loading and buffering behaviour, layout robustness, and any visible glitches, flicker, blank frames, seams, clipping, or crashes.
   - **Overall:** Is this a credible, impressive real-time 3D city tour that fulfils the brief? What is the single most valuable change for one revision?
5. **Prioritise the feedback.** Separate:
   - **Blockers / bugs** (with timestamp or repro steps),
   - **High-impact improvements** (visual, interaction, pacing, audio),
   - **Polish / nice-to-haves**.
   Be honest and specific, including what already works well; do not pad with generic praise. You may include a compact act-by-act/timestamped table. Do not speculate about source code or implementation.

## Deliverable in your workspace
Write your review as `feedback.md` in the root of your workspace. It should be self-contained Markdown, perhaps 900–1800 words, covering: environment/setup used, how you experienced the full pass, first impressions, act-by-act or timestamped observations, strengths, issues (with severity and timestamps), prioritised recommendations for the single revision, and a final verdict.

Then commit **only** `feedback.md` locally in your own workspace:
- If there is no Git repository yet, run `git init` in your workspace root and set a local `user.name` and `user.email` (local config only).
- Exclude browser/profile/audio/notes from Git using `.git/info/exclude` (for example entries for `.reviewer-profile/`, `LibreWolf/`, the `.flac` file, screenshots). Do not commit the soundtrack, LibreWolf, or the draft source.
- `git add feedback.md` and `git commit -m "Independent review of draft"`.
- Do not push or publish anything. Do not edit `feedback.md` after committing.

In your final reply, report:
1. the **absolute path** of your unedited `feedback.md`, and
2. the **full 40-character Git commit ID** (`git log -1 --format=%H`) of the commit containing it,
plus a one-paragraph summary of your verdict. The operator will pass only the absolute `feedback.md` path back to the creator.
