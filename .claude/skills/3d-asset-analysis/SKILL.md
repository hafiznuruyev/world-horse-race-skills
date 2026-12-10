---
name: 3d-asset-analysis
description: Inspect horse-and-jockey GLB/GLTF assets, coordinate systems, scale, skeletons, meshes, materials, textures, and embedded animations. Use when a 3D model is supplied or imported.
---

# 3D Asset Analysis

## Mission
Determine whether supplied horse-and-jockey assets are suitable for a realistic real-time race scene, and produce a precise integration and optimization report before modifying the scene.

## Inputs to inspect
- `.glb`, `.gltf`, `.fbx`, texture images, animation clips, and any asset documentation.
- Source license and redistribution/use permissions.
- Reference images or video showing the intended horse, rider, tack, and appearance.

## Inspection workflow
1. Inventory all files and identify external dependencies and missing textures.
2. Inspect scene hierarchy, node names, mesh count, vertex/index counts, materials, texture dimensions, and animation clips.
3. Inspect skeleton hierarchy, bone names, skin weights, bind pose, and whether horse and rider use separate or shared rigs.
4. Establish forward/up axes, origin, scale, ground contact, and model facing direction.
5. Check horse anatomy and rider placement: saddle position, hip alignment, knee/ankle/foot contact, hand/rein position, and rider orientation.
6. Check normals, tangents, transparency, material type, texture color space, and visible defects.
7. Estimate runtime cost and propose optimization that preserves silhouette and animation quality.
8. Produce a report before changing the asset or scene.

## Integration principles
- Preserve the original asset. Work on a copy or use non-destructive transforms.
- Do not guess scale or orientation. Measure and document the correction.
- Keep horse and jockey transforms predictable and hierarchical.
- If the rider is separate, determine whether it can be attached to a saddle anchor or requires a rig/retargeting workflow.
- Never claim an animation exists until the actual asset has been inspected.
- Do not discard textures or animation clips without approval.

## Optimization options to evaluate
- Texture resizing and compression (KTX2/Basis where supported).
- Mesh simplification or LODs where visual quality permits.
- Material consolidation and draw-call reduction.
- Animation compression and removal of unused data only after validation.
- GPU instancing for repeated non-animated props, not for independently animated horses.

## Report format
- Asset inventory and dependencies.
- Hierarchy and skeleton findings.
- Axes, scale, origin, and required transforms.
- Embedded animation inventory.
- Rider fit and anatomical issues.
- Visual defects and performance risks.
- Recommended integration plan, ordered by risk.

## Acceptance checks
- Model faces the documented forward direction.
- Hooves rest at the intended ground plane.
- Rider is correctly oriented and seated without visible penetration or floating.
- Required textures load and materials render correctly.
- Required animation clips remain available after any conversion.
- Any optimization is compared against the original asset visually.
