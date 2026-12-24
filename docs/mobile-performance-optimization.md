# Mobile performance optimization

This document is the measurement-first plan for improving Starling on Android.
It deliberately avoids changing global graphics defaults until measurements show
which part of the frame is limiting a device.

## Current baseline

The Android release build already uses the `fast` profile, with release
optimization, fat LTO and a single codegen unit. The preview workflow uses
`quick`, which also inherits release optimization. Increasing compiler
optimization flags further is unlikely to be the highest-value change.

Android first-run settings are tiered. They cap the frame rate at 60, keep
simulation distance short, reduce expensive clouds and particles on lower tiers,
use Mobile far terrain, and enable hidden leaf-face culling. Render resolution
starts at 100% intentionally: a lower internal resolution can be slower on
geometry-bound tiled mobile GPUs when the extra full-screen upscale pass costs
more than the saved pixel work.

The graphics presets already enable asynchronous entity and particle culling,
GPU culling in Auto mode, block-entity caches, cave culling and unthrottled mesh
uploads. Any changes to these systems must preserve their correctness and
fallback behavior.

## Optimization sequence

1. Capture a repeatable baseline on each target device. Record the device/GPU,
   Android version, graphics API, world, render and simulation distances, shader
   pack, resolution scale, battery/thermal state and whether the test is in a
   menu, loading a world or moving in-world.
2. Export a diagnostic ZIP after a representative session. Use the one-second
   frame/CPU/GPU summaries and detailed GPU pass timings where supported.
3. Classify the bottleneck before editing:
   - GPU-bound: prioritize expensive render passes, overdraw, terrain LOD and
     texture bandwidth.
   - CPU-bound: inspect main/render-thread spans, entity ticking, chunk rebuild
     scheduling and worker contention.
   - Streaming-bound: inspect chunk queues, upload budgets and resource loading.
   - Thermally limited: compare cold-start and sustained results; avoid chasing
     short-lived peak FPS.
4. Change one subsystem at a time. Keep a correctness fallback and avoid
   device-wide assumptions based on one GPU.
5. Compare before/after p50, p95 and p99 frame times, GPU pass times, memory,
   queue depth and thermal state. Reject a change that improves averages while
   materially worsening frame-time tails, stability or visual correctness.
6. Run the Android diagnostics host tests and build at least the ARM64 APK.
   Device validation is required before calling a performance change successful.

## Required validation

- `python tools/test_android_diagnostics.py`
- ARM64 APK build with `python packaging/android/build_apk.py --abi arm64-v8a`
- A/B device run using the same world and route, first cold and then sustained.
- Check for missing chunks, flicker, stale occlusion, crashes and thermal
  throttling.

## Next implementation targets

After the first diagnostic capture, select the single largest measured cost.
Likely areas to investigate are chunk mesh rebuild scheduling, CPU-side entity
work, GPU terrain pass cost, and upload/streaming stalls. Do not enable dynamic
resolution globally: its upscaling pass can regress performance on mobile GPUs
that are limited by geometry rather than pixel fill rate.
