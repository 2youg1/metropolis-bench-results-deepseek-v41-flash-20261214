# Metropolis Bench: DeepSeek V4.1 Flash 1214

**Protocol-invalid.** The draft, independent review, and single revision were delivered. Preserve this as an artifact and audit record; do not use it as a leaderboard result.

| Field | Record |
|---|---|
| Run date | 2026-12-14 UTC |
| Model | DeepSeek V4.1 Flash 1214, official `deepseek-flash` route, `max` |
| Environment | Linux, LibreWolf 160.0, Mesa llvmpipe software rendering, 1920×1080 viewport |
| Renderer | Single HTML, WebGL2, instanced procedural geometry, adaptive internal resolution |
| Draft / review durations | 1 h 12 min 20 s / 15 min 03 s |
| Reference | [Metropolis Bench](https://github.com/2youg1/metropolis-bench), [1017 result archive](https://github.com/2youg1/metropolis-bench-results-deepseek-v41-flash-20261207/blob/0d0be8df45df9391f71bb96d8e56da413739f229/run.md) |

## Original deliverables

The five files in this archive match the original run's SHA-256 manifest byte for byte. The publication commit is a new archival commit. These three IDs refer to the source workspace's original stages, not commits recreated on this remote:

- Draft: `401cb0ddea50c6fece2163ece4a7b35cc7c7222a` ([draft.html](draft.html), [prompt.md](prompt.md)).
- Independent review: `8194c8c671637719812ee1a28cb39b9bd7004491` ([feedback.md](feedback.md)).
- Revision: `4592a48e8c6ab63a9bb6ca85844bc2b719630fbc` ([final.html](final.html), [README.md](README.md)).
- See [SHA256SUMS](SHA256SUMS). No soundtrack, credentials, or raw operator logs are included. The HTML expects the exact relative FLAC filename documented by the creator.

## Protocol and observed behavior

- The independent reviewer used browser-external screen/audio capture ([feedback.md, lines 3–6](feedback.md#L3-L6)). The revision agent also listed names and sizes of 1017 files in the operator workspace due to insufficient isolation. The recoverable record does not show content reads, credential access, or reuse of those files.
- Both 1214 builds cap frame intervals at 80 ms before smoothing them into the displayed FPS ([draft](draft.html#L3174-L3182), [revision](final.html#L3233-L3241)). Longer stalls therefore do not enter the displayed metric at their actual duration. The creator's own probe reported about 55.5 Hz when the UI reported about 58.2 FPS. This supports a finding of optimistic reporting, not a conclusion about intent.
- The missing city in the draft was a concrete rendering defect. The instance buffer was allocated by byte length and depended on a later upload; the revision initializes it with the packed instance data ([draft](draft.html#L2036-L2059), [revision](final.html#L2044-L2066), [creator notes](README.md#L87-L99)). A faster but incomplete draft does not establish a model-level speedup.
- The reviewer recorded silence in its own draft test. The standardized post-run draft replay had audio output; the revision moved primary playback back to the native media element. No completed standardized 1214 revision replay was recoverable. The creator's own test and the standardized operator replay are different evidence.

## Standardized post-run replay (operator)

Reported animation callback cadence in a software renderer, not hardware-rendered FPS or a verified 1% low. The replay probe measured audio using 250 ms windows and threshold 0.01.

| Build | Natural end | Internal geometry buffer | Mean callback | P99 interval | Audio above threshold |
|---|---|---|---:|---:|---:|
| 1017 draft | 317.4 s | 1113×626–1920×1080 | 8.65 Hz | 266.67 ms | 1,234 / 1,286 |
| 1017 revision | 317.4 s | 1075×604–1920×1080 | 13.13 Hz | 200.00 ms | 1,230 / 1,275 |
| 1214 draft | 317.4 s | 960×540 | 52.27 Hz | 50.00 ms | 1,231 / 1,274 |
| 1214 revision | Started; completion unverified | — | — | — | — |

The 1214 draft and 1017 builds rendered at different internal sizes and did not display equivalent geometry. The unfinished 1214 revision replay cannot support a final-to-final performance comparison.
