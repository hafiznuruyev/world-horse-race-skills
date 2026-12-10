---
name: babylonjs-development
description: Build and maintain modular Babylon.js applications with Vite, scene lifecycle, asset loading, input, and browser-safe rendering. Use when implementing or reviewing the World Horse Race 3D client.
---

# Babylon.js Development

## Mission
Deliver a maintainable, modular Babylon.js client for World Horse Race. Prioritize a convincing broadcast-quality race experience while keeping the application debuggable and performant.

## Project constraints
- Use Babylon.js with the existing Vite vanilla-JavaScript client unless the project owner explicitly approves a change.
- Keep scene systems modular: environment, track, horses, cameras, UI, lighting, effects, and race integration should have clear ownership.
- Inspect the existing repository and current architecture before proposing file paths or replacing files.
- Do not rewrite the backend, database, API contracts, gift logic, race rules, or leaderboard logic without explicit permission.
- Do not invent current file contents. Read the actual files before editing.
- When editing, provide complete replacement file contents when practical, not vague instructions to delete scattered fragments.

## Required workflow
1. Inspect package versions, entry points, scene setup, asset-loading code, and existing modules.
2. Identify the smallest coherent change and list affected files.
3. Confirm Babylon.js API compatibility with the installed version and official documentation.
4. Implement with explicit imports, deterministic initialization, and safe cleanup/disposal.
5. Handle loading failures, missing assets, WebGL capability differences, and resize events.
6. Verify in a real browser when execution tools are available. If not available, clearly state what could not be run.
7. Report changed files, verification performed, known risks, and next action.

## Engineering standards
- Avoid monolithic `main.js`; keep modules focused and interfaces explicit.
- Avoid duplicate engine, scene, render-loop, or event-listener creation.
- Dispose meshes, materials, textures, observers, and event handlers when no longer needed.
- Use `TransformNode` or clear parent hierarchies for grouped objects.
- Keep world units, coordinate axes, forward direction, and scale conventions documented.
- Avoid expensive per-frame allocations and repeated scene searches.
- Prefer instancing or thin instances for repeated scenery where appropriate.
- Use asset containers or controlled loading where suitable; show loading/error states.
- Never silently degrade visual quality. State any fallback and why it is needed.

## Deliverables
For each implementation task provide:
- concise design decision;
- exact files to create/change;
- complete code for changed files;
- integration steps;
- browser verification checklist;
- performance and regression notes.

## Acceptance checks
- The scene initializes without uncaught console errors.
- Resizing preserves the intended composition and aspect ratio.
- Re-entering or restarting a scene does not duplicate render loops or listeners.
- Asset failures produce a useful error rather than a permanently blank scene.
- No backend/database behavior changes without explicit approval.
