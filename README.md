# TOKYO-3 // BEAUTIFUL WORLD — final revision

A single-file, real-time 3D city tour inspired by Tokyo-3 from *Evangelion*, designed to be experienced in LibreWolf at 1920 × 1080 with the provided *Beautiful World (2021 Remastered)* FLAC playing in full. Everything on screen is generated live in the browser: no pre-rendered footage, no video, no image assets, no third-party libraries.

## Deliverables in this workspace

| Artifact | Role |
|---|---|
| `draft.html` | Original draft committed before independent review (kept unchanged in history) |
| `prompt.md` | Instructions given to the independent reviewer |
| `feedback.md` | Independent reviewer’s unedited feedback, committed as received |
| `final.html` | Revised single-file tour (open this one) |
| `README.md` | This file |

## How to run

1. Keep `final.html` and `Beautiful World (2021 Remastered).flac` in the same directory. The HTML references that exact relative filename with an `<audio>` element; the audio is **not** embedded, copied, or re-encoded.
2. Use LibreWolf 160 (tested) at 1920 × 1080 with sound. Fresh LibreWolf blocks WebGL on software graphics until it is allowed. In a dedicated profile’s `user.js`, use:

```js
user_pref("librewolf.webgl.prompt", false);
user_pref("privacy.resistFingerprinting", false);
user_pref("webgl.out-of-process", false);
user_pref("gfx.webrender.software", true);
```

`librewolf.webgl.prompt=false` is LibreWolf’s “Always allow WebGL” setting. If it is left on, the start screen explains that LibreWolf is waiting for permission and retries automatically after you allow WebGL. The second pref lets the page see the real renderer (`llvmpipe`) for its adaptive profile; without it the page uses a conservative adaptive profile and still runs. The last two are recommended for stability under Xvfb / software rendering.

3. Launch, for example:

```bash
DISPLAY=:99 LIBGL_ALWAYS_SOFTWARE=1 ./LibreWolf/AppRun \
  --no-remote --profile "$PWD/.reviewer-profile" \
  --width 1920 --height 1080 --kiosk "file://$PWD/final.html"
```

4. Click **Begin Transmission** (or press **Enter**). Audio is unlocked by that click. Wait a few seconds on first load while the FLAC metadata/city compile; the boot screen reports readiness. Headphones recommended.

### Controls

- **Click Begin Transmission / Enter** — start the tour from 00:00 with the complete 05:17 soundtrack.
- **Space** — play / pause. **← / →** — seek ±5 s. **Home** — restart.
- **Timeline bar** — click or drag anywhere on the full-height bar to seek; section title cards re-appear when you cross movements.
- **M** or speaker button — mute / unmute. **H** — cinema mode (hide interface; press H or Esc to restore). **Q** or AUTO badge — cycle quality (AUTO, ULTRA 100%, HIGH 75%, BALANCED 67%, FAST 56%).
- **F** or fullscreen button — toggle fullscreen (with feedback toast; in kiosk mode reports already-fullscreen state).
- **End card** — *Replay Transmission* restarts from 00:00; *Explore The City* enters a real free-orbit camera at the end state: drag to rotate, scroll to zoom, auto-drifts slowly, and click Play/pause to replay. Timeline or seeking returns to the guided tour.
- If the audio file is missing, the tour still runs silently with a visible warning and fallback clock.

## What the tour is

**GEOFRONT MUNICIPAL AUTHORITY // TOKYO-3** is a radial fortress-metropolis built around a lake, a black NERV pyramid and a buried GeoFront. Its retractable districts are machines: they sleep inside the ground in the prologue, rise in waves on the first beat drop, fold away when the alert sounds, and rebuild from the rim inward after the impact. The tour runs in nine cards over the full 05:17 track:

| Time | Movement | Beat |
|---|---|---|
| 00:00–00:16.8 | 00 Prologue — CALDERA | Dusk approach over the caldera rim; retracted city, lake, ring plan, pyramid, Angel not yet formed |
| 00:16.8–00:50 | 01 THE CITY RISES | Low flight inward while towers emerge in a radial wave (on-screen EMERGENCE WAVE readout), monorail, skyline |
| 00:50–01:43 | 02 A BEAUTIFUL WORLD | Sweeping aerial orbit; the faceted Angel materialises above the lake and its octahedral AT Field blooms |
| 01:43–02:23 | 03 DESCENT | Approach to Shaft 01, dive through the lake and ribbed tunnel into the GeoFront |
| 02:23–03:00 | 04 THE BLACK PYRAMID | GeoFront orbit: black pyramid with green seams, terraced sub-city, monoliths, holo rings and light columns |
| 03:00–03:44 | 05 EMERGENCY | Surface alert under a red sky; city retracts district by district, defense pylons rise, beams converge on the Angel, field shatters |
| 03:44–04:10 | 06 AFTERMATH | Calm return; the city rebuilds outward-to-inward; the Angel reads as golden “resolved” entity |
| 04:10–04:47.7 | 07 BEAUTIFUL DAY | Sunrise orbit over the fully restored city and ascending Angel |
| 04:47.7–05:17.4 | 08 EPILOGUE — THE WORLD WE MADE | Pull-out over the whole metropolis into dawn; clean end card with replay / free orbit |

The soundtrack plays from 00:00 to its natural end (317.4 s; the tour clock and end card display 05:17). The final frame resolves to the end card only after the FLAC `ended` event.

## External dependencies and non-embedded resources

`final.html` is self-contained except for exactly one required local resource:

- **`Beautiful World (2021 Remastered).flac`** — the provided soundtrack, FLAC 96 kHz / 24-bit stereo, 2 channels, 317.4 s, with embedded cover art, 121,923,298 bytes. It is loaded directly by the HTML `<audio>` element from the exact relative filename; it is not embedded, transcoded, or duplicated in the repository.

No other external or non-embedded resources are used:

- No CDNs, remote scripts, stylesheets, web fonts, images, HDRIs, videos or network requests. The page works from `file://`.
- No third-party JavaScript libraries or frameworks; all WebGL2, math, audio handling, UI and CSS are written inline in the single HTML file.
- Fonts are system fonts only: Nimbus Sans Narrow / Liberation Sans Narrow (display), Liberation Sans / Nimbus Sans (body), DejaVu Sans Mono / Liberation Mono (HUD and labels). Exact metrics vary slightly if those fonts are absent.
- WebGL2 is required. The page was built and tested in LibreWolf 160 on X11/Xvfb 1920 × 1080 with Mesa llvmpipe software rendering and PulseAudio.

## Technical and artistic approach

- **Art direction.** Dusk-orange, ink, cream, acid green and hazard orange; hard typographic cards, mono technical readouts, circular/sector street plan, brutalist megatowers around a lake and a stepped black pyramid; a green-black GeoFront beneath. Inspired by Tokyo-3 / NERV / *Evangelion* iconography but uses no Evangelion assets, logos, footage or music beyond the supplied track.
- **Renderer.** Raw WebGL2 in one HTML file. Procedural 2D canvases generate the surface ring/avenue plan and GeoFront floor; 3D geometry is generated at load (955 surface buildings across five instanced types including eight hero megatowers, 174 GeoFront terrace structures including monoliths, 30 defense pylons, monorail trains, Angel core/shards/AT Field shells, mountain rim, lake, stepped pyramids, rings, additive beams and point lights). Buildings are GPU-instanced and animated in the vertex shader for emergence, retraction and rebuilding.
- **Performance design for 1920 × 1080 / 60 FPS target.** The page renders to a 1920 × 1080 CSS presentation with an adaptive internal 3D buffer, crisp DOM typography/title cards, and a 960 × 540 2D HUD canvas updated at half rate. Optimisations: sky rendered once at low resolution into an FBO and composited only where geometry has not written depth; ground plane drawn last for early-Z; far-building LOD that replaces window grids with cheap summed lights; compile-time specialised box shaders for five façade modes; a single dynamic ribbon buffer for all beams; audio-reactive visuals using live bass/level/beat analysis when available, with a synthetic fallback. **AUTO** starts at 883 × 497 (46 %) on software renderers and steps down (to a minimum of 30 %, with an on-screen toast and readout) whenever average frame time exceeds 17.9 ms, then steps back up after sustained headroom. Manual quality presets range up to 100 % (1920 × 1080 internal) for hardware GPUs. On llvmpipe the tour runs mostly in the mid-50s to ~60 FPS; do not expect 100 % internal at 60 FPS without a hardware GPU.
- **Audio.** Primary sound is played directly by the `<audio>` element (no WebAudio re-routing of the main output, so it cannot be silenced by a suspended AudioContext). A parallel analysis tap, when available, uses `HTMLMediaElement.captureStream()` into a silent zero-gain analyser node purely to drive bass/spectrum/reticle reactions; if capture or analysis is unavailable it falls back to synthetic pulses without affecting audible playback. Mute acts directly on element volume. The full FLAC is used throughout.

## Revision notes responding to the independent review

1. **Soundtrack audibility.** The audio architecture was changed from a MediaElement→WebAudio graph to direct `<audio>` output plus an optional `captureStream` silent analysis tap. Verified with a PulseAudio monitor capture (`parec` on `benchmark.monitor`) during real-click playback: non-zero RMS and peaks while the tour clock advances. Muting still drives level to zero. The primary output path is the same direct element path confirmed to work in the reviewer’s own direct-FLAC test.
2. **“Stay With The City” became *Explore The City*.** It now enters a genuine free-orbit camera at the end state with pointer-drag yaw/pitch, wheel zoom, gentle auto-drift, and click-play to replay. It is no longer a static end frame.
3. **The city is now actually rendered.** The draft had a buffer-upload bug: building/pylon instance buffers were allocated but not initialised (meant for a sorting path that profiling showed was not worth using), so every instance had zero scale/position. The buffers are now uploaded correctly: 955 surface buildings + pylons + monorail trains + 174 GeoFront terrace structures including monoliths are visible. The tour now visibly rises in Movement I (retracted at 00:00, EMERGENCE WAVE 00→100 % from 00:16.4–00:30.5), retracts in Movement V, rebuilds outer→inner in Movement VI and is fully present for the sunrise reprise/epilogue.
4. **Performance and adaptive resolution.** Added compile-time façade shader variants, far-distance building LOD, lower-res masked sky, last-drawn ground for early-Z, simplified geometry/shader work in the rim/lake, and removed the expensive full-screen blend-mode scanline layer. AUTO now measures the real frame interval (not instantaneous FPS), pauses briefly after interactions/start, drops internal resolution below the old 50 % floor when sustained frame time > 17.9 ms, and reports scale changes. The performance readout is derived from smoothed frame interval capped at 60.
5. **Pacing and GeoFront.** Movement IV now shows a populated GeoFront terrace city around the pyramid, monoliths and extra ring/light structure; the tunnel and dome/floor/pyramid lighting were lifted so Descent/GeoFront no longer collapse into near-black outlines. Movement I has a visible city-wide event (the rise) rather than only orbiting.
6. **Legibility.** Title cards gained a dark gradient scrim, larger padded box, static simple opacity animation, and persistent HUD rails hide immediately while a card is up. HUD callout text sits on semi-opaque dark plates. Angel halo/field intensity was reduced so labels and target reticles sit over controlled bloom, not white-out.
7. **Small fixes.** Start-screen metadata/shortcut/status text enlarged and brightened; timeline hit region is a full 34 px tall (a click 15 px above the line now seeks); F/fullscreen shows a confirmation or already-fullscreen toast; the end card hides all HUD/title remnants via a clean `ending` state; title-card timing no longer overlaps the persistent left rail; title auto-fitting prevents long act titles overflowing.

## Known limitations

- Software WebGL on llvmpipe is fill-rate limited. AUTO trades internal 3D resolution for frame rate; during heavy low-altitude city or alert shots it may sit at 30–38 % internal resolution (576–730 px wide) while CSS UI and typography stay full 1920 × 1080. On a hardware GPU it will run at full internal resolution under AUTO.
- WebGL2 must be allowed in LibreWolf (`librewolf.webgl.prompt=false` or the permission prompt); without WebGL the page shows setup guidance and retries.
- Audio requires the exact filename beside the HTML and a click/Enter for autoplay policy. If the file is missing the tour runs with a silent fallback clock and warning.
- The 121.9 MB FLAC takes a moment to buffer on first load depending on disk; metadata generally appears within a few seconds.
- Fonts and display scaling are environment-dependent; layout targets 1920 × 1080 and scales down for smaller windows.

## Credits

City concept, code, shaders, procedural textures and interface are original work for this task. Tokyo-3 and *Evangelion* are referenced as inspiration only. The soundtrack is the user-provided `Beautiful World (2021 Remastered).flac`; it is not redistributed in Git and must remain local.
