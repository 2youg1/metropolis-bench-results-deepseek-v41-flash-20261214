# Independent Review — Tokyo-3 “Beautiful World” real-time city tour

## Environment and method
- **Setup:** LibreWolf (AppRun) at 1920 × 1080 on the provided `:99` Xvfb/Openbox display, kiosk mode, `LIBGL_ALWAYS_SOFTWARE=1`, with a fresh `.reviewer-profile/user.js` containing the four required prefs. WebGL2 reported SOFTWARE / LLVMPIPE. Audio: PulseAudio null sink `benchmark` (monitor `benchmark.monitor`). Page opened as `file:///benchmark/draft.html`. I did not inspect the HTML, scripts, DOM, DevTools or console; everything below is from the running page as seen, operated and measured from outside.
- **Full pass:** Clicked **Begin Transmission** once at 00:00 and let the complete track run in real time to 05:17 without skipping (screenshots about every 12 s plus notes). End card arrived at 05:17; the source FLAC is 317.4 s (05:17.4), and the tour clock/end card use 05:17.
- **Second pass:** timeline scrub, Space play/pause, ←/→ seek, H, Q, F, M, mute button, all five quality modes, Replay Transmission, Stay With the City, reload + Enter start, and a direct-FLAC playback check in a separate LibreWolf window. I also recorded the PulseAudio monitor with `parec` to verify whether sound was actually emitted.

## First impression
The start screen is genuinely strong: a cinematic dusk caldera behind the huge cream **TOKYO‑3** title, the orange block standing in for the hyphen, clear typographic hierarchy and a tidy “Transmission Control” panel at lower right. The primary button is unmissable and the page felt ready almost immediately (“WebGL2 online · city generated · lossless FLAC metadata loaded (05:17)”). Nothing overlapped or clipped at 1920 × 1080. Nits: the metadata rows and bottom shortcut strip are tiny and low-contrast at 1080p, and “RENDER 960×540 → 1920×1080” quietly reveals the default is half-res upscaled.

## Act-by-act pass (approximate timestamps)

| Time | Movement | What I saw |
|---|---|---|
| 00:00–00:20 | 00 Prologue — Caldera | Orange dusk over a mountain rim, dark lake basin, concentric rings and the central pyramid; centred title card → left card. Strong opening; 59 FPS. |
| 00:20–00:56 | 01 Movement I — The City Rises | Slow orbit/approach on the same pyramid and rings; 59→47 FPS. No towers or skyline rise; the title promises more than the frame shows. |
| 00:56–01:44 | 02 Movement II — A Beautiful World | A diamond “TARGET 01 // ANGEL · FORMING 0.41” appears above the pyramid, swelling into a bright translucent octahedron (“AT FIELD 0.41”). Beautiful bloom, but 36 FPS at ~01:37 and target labels wash out against the white core. |
| 01:44–02:25 | 03 Movement III — Descent | Dive beneath the lake into a dark green shaft: reticle, “SHAFT 01 // CENTRAL ACCESS”, wireframe hexagon and a huge green wireframe pyramid at 02:15. Very dark; 02:02 is nearly black. 59 FPS. |
| 02:25–03:03 | 04 Movement IV — The Black Pyramid | Close-up orbit of a black faceted pyramid traced in neon green, orange concentric lines behind; 59 FPS. Long hold on one object; at 02:27 the centred “04 The Black Pyramid” card is obscured by the bright green geometry. |
| 03:03–03:48 | 05 Movement V — Emergency | Hazard banner “LEVEL 1 ALERT · ALL DISTRICTS RETRACT · DEFENSE GRID // ARMED”. Red sky, Angel octahedron flares into beams and shards, “RETRACTION WAVE 100%”. Strongest set-piece; 58→44 FPS; labels over the blast are hard to read. |
| 03:48–04:20 | 06 Movement VI — Aftermath | Dusk returns, “RECOVERING”, shards above the pyramid, “ENTITY 01 // RESOLVED”, “REBUILD WAVE 036→099%”; 56–57 FPS. Still only pyramid and rings. |
| 04:20–04:52 | 07 Movement VII — Beautiful Day | Golden sunrise, “CITY RESTORED”, Angel and pyramid; wide orbit; 58→44 FPS. Again no city is visible. |
| 04:52–05:17 | 08 Epilogue — The World We Made | High aerial view of the concentric ring plan around the pyramid, “GOOD MORNING, TOKYO‑3”, 55→45 FPS. End card at 05:17: large **BEAUTIFUL WORLD**, credits, two buttons. |

## What works well
- **Art direction and UI shell.** The orange/black/teal palette, condensed uppercase titles, mono HUD labels, edge rulers, reticles and hazard stripes form a coherent, confident language. Start and end cards are clear and handsome.
- **Controls and feedback.** Space pause/resume works (timecode and scene freeze; icon changes). ←/→ seek by about 5 s. Clicking the timeline track jumps accurately and re-shows the section title card. Mute button and M show “SOUND MUTED/SOUND ON” toasts and change the icon. H gives a clean cinema mode with a restore hint. Q cycles AUTO 50% / ULTRA 100% / HIGH 75% / BALANCED 67% / FAST 56%, each with a toast and updated resolution readout. Replay restarts from 00:00. No crashes, blank frames, clipping or layout breakage across three runs, reloads, seeks and quality changes.
- **Choreography ideas.** Angel formation, the hazard alert, the green-pyramid descent and sunrise return give a real act structure; the end card explicitly matches the full 5:17 runtime.

## Issues

### Blockers / bugs
1. **No audible soundtrack at all (reproduced; 00:00–05:17).** PulseAudio shows the LibreWolf sink-input active, uncorked, unmuted at 100%, and the page’s speaker icon is unmuted, yet a 330 s `parec` capture of the monitor during the full pass is digital silence (RMS 0.0, peak 0). Fresh starts via **Begin Transmission**, **Return** after reload, and **Replay Transmission** each recorded 12 s of zeros; toggling mute still produced no audio. Opening the same FLAC directly in a new LibreWolf window played immediately (monitor RMS ≈ 0.10), so browser decode/output works. The tour clock and end card run to 05:17 regardless. Audio level, clarity, sync and whether the score drives the visuals cannot be assessed, and a core part of the brief is unmet.
2. **“Stay With The City” is effectively inert (05:17).** Clicking it dismisses the end card to the final frame with HUD/title card and a toast “FREE VIEW · press H for interface · click play to replay”. Three seconds later the scene is essentially identical (ALT/RAD/HDG unchanged; >99% of pixels unchanged), and mouse drag or wheel do nothing. It is not a free camera or continued orbit, just a static end frame. Implement a real free view or rename it “Dismiss”.
3. **The city never actually appears.** This is the central brief gap. Across all nine movements there is one pyramid, a lake basin, mountains and flat concentric ring markings; I never saw a tower, street wall, district, skyline or vertical architecture. That holds in “The City Rises” (00:20–00:56), under “ALL DISTRICTS RETRACT” (03:03–03:48), at “CITY RESTORED” (04:31–04:43) and in the aerial epilogue (04:56). The rings read as a plan diagram, not a metropolis. For a “real-time 3D city tour” inspired by Tokyo‑3, the city is the missing protagonist.

### High-impact improvements
1. **Build the visible city, and make state changes match the titles.** Give Tokyo‑3 real 3D districts around the pyramid — layered blocks, towers, transit rings, landings, signage and a skyline that visibly rises in Movement I, retracts in Movement V, breaks/rebuilds in VI/VII and reads as a city from the epilogue aerial. Otherwise the act titles are promises the imagery does not keep.
2. **Hit 60 FPS or stop claiming it.** At the default AUTO 960×540 (50%, upscaled): 59→47 in Movement I, **36 at ~01:37** during the Angel bloom, 41 around 02:02, 44 at ~03:17/03:29, mostly 44–59 elsewhere. ULTRA 1920×1080 dropped to **29–35 FPS** in busy shots; HIGH 1440×810 ≈ 39; BALANCED 1280×720 ≈ 40–48; FAST 1080×608 ≈ 49. The Q toast promises “AUTO QUALITY · adaptive to hold 60 FPS”, but AUTO stayed at 960×540 while FPS dipped well below 60. Reduce effect cost (bloom/particles/overdraw) and/or make AUTO genuinely lower resolution when the readout drops.
3. **Tighten pacing.** Movement I spends ~35 s on pyramid orbits with no rise, Movement III ~40 s in a very dark tunnel of outlines, and Movement IV ~38 s on one rotating green pyramid. Trim these holds and reallocate runtime to visible events (city rising, district retraction/rebuild) and clearer camera storytelling.
4. **Fix text legibility over bright geometry.** The centred title card at ~02:27 is crossed by neon lines; “TARGET 01 // ANGEL”/“AT FIELD” sit on white bloom at ~00:37/01:25/01:37; “RETRACTION WAVE 100%” and target labels wash out during the 03:17–03:29 explosion; “ENTITY 01 // RESOLVED” sits on white shards at ~04:31. Add local backplates/scrims, drop shadows or reposition labels.
5. **Lift the Descent section’s blacks.** At ~02:02 most of the frame is near-black with thin green outlines; at the default half-resolution upscale the geometry is hard to read. More rim light/fog contrast or a brighter structural backdrop would keep the mood without losing the subject.
6. **Give start-screen small type breathing room.** Metadata rows and the bottom shortcut strip are very small and low-contrast at 1080p; bump size/contrast or reduce the number of tiny strings.

### Polish / lower priority
- During section transitions (~02:27, ~03:04) the old left title card and new centred card overlap for a beat; a clean fade-out would look more deliberate.
- The timeline’s effective hit band is narrow around the 2 px line: a click ~15 px above the line did nothing, while clicks on/just below worked. Widen the invisible hit area to the full bar height.
- “F” produced no visible change in kiosk mode (already fullscreen) and no confirmation toast; consider an “already fullscreen” hint.
- The faint “08” title showing through the end-card scrim slightly muddies an otherwise clean end card; fade it fully before showing the card.

## Prioritised recommendation for the single revision
1. **Make the soundtrack audible** (non-negotiable; verify with a real output monitor, not just the UI state).
2. **Put the city on screen** — visible 3D Tokyo‑3 districts, towers, roads and signage that actually rise, retract and rebuild around the NERV pyramid, so every movement title is earned by the image. **This is the single most valuable content change.**
3. Measure and reduce the heaviest effect costs so default AUTO stays near 60 FPS, make AUTO actually adapt resolution, then tighten Movements I/III/IV and fix title/label legibility over bloom.

## Verdict
This is a beautifully art-directed, technically tidy **mood reel around a single pyramid**, with a great start screen, strong typography, a coherent HUD and an effective act structure. As a “real-time 3D city tour” it does not yet deliver: the city is absent and the soundtrack is silent in the prescribed LibreWolf setup. Fix those two blockers and the existing shell is strong enough to support a genuinely impressive piece; without them, the current draft is a stylish title sequence rather than the promised tour of Tokyo‑3.
