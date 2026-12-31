<p align="center"><img src="docs/assets/banner.svg" alt="ge-cache banner: stacked resource layers with a check mark" width="760"></p>

# ge-cache

Safe reuse of converted PSP textures, palettes and vertex data across frames: sound identity, invalidation and lifetime, so unchanged resources are not decoded and uploaded again.

**Status: paused since 29 December 2026; the first cache work is merged into ge-gxm.** This repository holds documentation only. Caches live in the
renderer they serve, so no second copy has to be kept in step.

- ge-gxm keeps decoded textures from frame to frame since [PR 2](https://github.com/mrfiskare/ge-gxm/pull/2).
- [PR 6](https://github.com/mrfiskare/ge-gxm/pull/6) keeps the textures every frame uses when a scene has more than
  fit, and checks unchanged ones for less. Over 1,101 recorded frames replayed on a PC, textures decoded again fall from
  26,589 to 11,534. On a Vita it passes the suite, and three test frames take 0.4 to 1.6% less time. Method and limits
  are in ge-gxm's `docs/validation.md`.
- Bringing the model of the GE's texture cache up to date was the next candidate and is left as it is. It costs up to 29%
  of the instructions in recordings that stop a list hundreds of times or more per frame, but at most 0.4% in the sampled
  ones that stop it 21 times or fewer. SOCOM Fireteam Bravo 3 and Need for Speed Carbon have recordings of both kinds, so
  it comes from how a frame was recorded. Counted on a PC with callgrind, 78 recordings.
- Vertex data is not kept between frames, and 16-bit textures are kept as 32-bit colours.

## Purpose

Converting and uploading the same PSP texture or vertex data every frame wastes CPU, memory
bandwidth and GPU memory. NativeRes already has a texture cache (with periodic re-verification) and a
vertex cache; ge-gxm keeps decoded textures and uploads vertices per scene. ge-cache measures decode and upload costs and hit
rates first. It then delivers bounded, invalidation-safe reuse where the existing structures fall short,
as a module or patch for the real renderer.

## Scope and non-goals

- **In scope:** resource keys (address, stride, format, size, mip state, CLUT identity and version),
  invalidation from available capture metadata, generations, fence-aware retirement, memory caps and
  eviction, persistent upload pools.
- **Non-goals:** acquiring raw PSP data (that is ge-capture), GXM draw scheduling, a generic asset
  system, duplicating caches that already work, frequent GPU readbacks, or full-RAM hashing without
  measurement.

## Ecosystem position

The ecosystem draws PSP games at the Vita's native 960×544 with GXM, alongside Sony's untouched PSP GE
(dual rendering), in an optimized fork of [NativeRes](https://github.com/Divi-0/adrenaline-native-res).

| Repository | Role | Status |
|---|---|---|
| [ge-gxm](https://github.com/mrfiskare/ge-gxm) | PSP GE → Vita GXM translation core | Paused since 29 December 2026: accurate, but too slow in heavy games |
| [ge-bench](https://github.com/mrfiskare/ge-bench) | Baselines, profiling and regression measurements | In use, on a real Vita with real games too |
| [adrenaline-native-res](https://github.com/mrfiskare/adrenaline-native-res) | Integration fork of NativeRes; holds the current renderer, KZODG | Feature work paused for a review, 31 December 2026 |
| [ge-capture](https://github.com/mrfiskare/ge-capture) | Low-overhead, faithful live GE capture and transport | Implemented in the fork for ge-gxm; documentation only; paused |
| **ge-cache** (this repository) | Graphics resource reuse and invalidation | First work merged into ge-gxm; documentation only; paused |
| [ge-fast](https://github.com/mrfiskare/ge-fast) | Measured performance patches for ge-gxm | Patches taken into ge-gxm; paused |
| [ge-present](https://github.com/mrfiskare/ge-present) | Nonblocking frame delivery and pacing | Implemented for the ge-gxm build; paused |
| [ge-vita-companion](https://github.com/mrfiskare/ge-vita-companion) | Optional access to a physical Vita for hardware checks | In use |

Current direction: since 29 December 2026 the renderer under development is KZODG, in
[adrenaline-native-res](https://github.com/mrfiskare/adrenaline-native-res/tree/main/kzodg). It doesn't use ge-gxm, so the
repositories that served the ge-gxm build are paused, not abandoned.

## Build and test

There is nothing to build here. The cache and its tests are in ge-gxm: `sh tools/build.sh host` runs them.

## Acceptance criteria

- Measured workloads show a safe, observable reduction in redundant processing, or upstream is kept
  where it is already optimal.
- Memory stays bounded.
- Tests cover invalidation and eviction.
- A production adapter or patch exists.
- No visual regressions are accepted for speed, and device performance is not claimed from host cache
  metrics.

The full implementation brief, including the shared engineering rules, is in
[initial-one-shot.md](initial-one-shot.md). The verified upstream sources are listed in
[docs/references.md](docs/references.md).

## License and attribution

GPL-3.0-or-later; see [LICENSE](LICENSE). No third-party code is included at the scaffold stage. Code
later adapted from NativeRes (GPL-3.0-or-later) or PPSSPP (GPL-2.0-or-later) will keep its notices and
record its source revision. Game data, firmware and third-party frame dumps are never committed. This is
an independent community project, not affiliated with Sony or with the upstream projects it builds on.

## Contributing

Issues and pull requests are welcome. Keep changes small and measured. Include the commands you ran and
their real output, report host, Vita3K and hardware results separately, and never commit game content or
private dumps.

## AI disclosure

AI assistance is used for project planning, documentation and development. AI-generated changes are subject to testing and review; no claim of hardware validation is made without measured evidence. Contributions and issue reports are welcome.
