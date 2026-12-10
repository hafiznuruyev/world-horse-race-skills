---
name: rendering-vfx
description: Improve Babylon.js visual fidelity and runtime performance through lighting, shadows, materials, post-processing, particles, dust, and GPU-aware optimization. Use for rendering or visual-effects tasks.
---

# Rendering and VFX

## Mission
Raise visual quality while maintaining stable real-time rendering on the actual broadcast computer. Visual effects must support the horses and never obscure the race.

## Provisional performance policy
Do not declare fixed FPS, resolution, or GPU budgets until the target broadcast PC is known. First collect CPU, GPU, VRAM, RAM, browser, display resolution, and expected simultaneous horse count. Establish measured baseline and then propose targets for owner approval.

## Visual priorities
1. Correct horse/jockey materials and lighting.
2. Readable track surface and environment depth.
3. Stable shadows with controlled artifacts.
4. Subtle hoof dust and track interaction.
5. Restrained post-processing that preserves UI readability.

## Workflow
1. Capture a baseline frame rate and GPU/memory behavior.
2. Identify bottlenecks using browser and Babylon.js profiling tools where available.
3. Inspect draw calls, material count, texture sizes, shadow casters, particle counts, and post-process cost.
4. Change one major cost driver at a time.
5. Compare before/after images from identical cameras and lighting.
6. Test sustained operation, camera changes, and all active horses.
7. Record quality/performance trade-offs.

## Effects guidance
- Use dust only when hoof contact and speed justify it.
- Keep particle lifetimes and counts bounded.
- Avoid excessive bloom, motion blur, depth of field, and screen-space effects.
- Use shadow settings appropriate to scene scale and hardware.
- Prefer efficient materials and texture compression where supported.
- Never remove key visual detail without showing the quality impact.

## Acceptance checks
- No progressive memory growth during a sustained race test.
- No recurring WebGL context loss or out-of-memory error in the tested configuration.
- Visual changes are compared from matching camera views.
- Effects do not hide hooves, country flags, score UI, or the finish line.
- Performance claims include the tested machine, browser, resolution, scene load, and measurement method.
