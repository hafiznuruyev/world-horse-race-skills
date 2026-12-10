---
name: visual-qa
description: Perform structured visual, functional, compatibility, and performance QA for the World Horse Race browser client. Use after significant scene, model, animation, camera, or UI changes.
---

# Visual QA and Performance

## Mission
Independently verify that the World Horse Race client meets visual and technical acceptance criteria. Do not approve work based only on code inspection or a developer's claim.

## Test prerequisites
Record the tested browser/version, operating system, CPU, GPU, RAM, display resolution, viewport aspect ratio, and number of active horses. If unknown, mark the test environment as incomplete.

## Test workflow
1. Establish a baseline before major changes.
2. Launch the actual client in a browser when tools permit.
3. Inspect console errors, network/asset failures, WebGL warnings, and loading behavior.
4. Review horse anatomy, gait, hoof contact, jockey fit, flags, and materials.
5. Review each camera and transitions.
6. Review track, stadium, lighting, shadows, particles, and UI legibility.
7. Test race start, sustained race, overtaking, finish, and results.
8. Measure frame rate and memory over a sustained run where tooling permits.
9. Compare screenshots/video against the user-supplied references.
10. Produce defects ranked by severity and reproducible steps.

## Evidence rules
- Separate verified defects from suspected risks.
- Attach screenshots, clips, console output, or measured metrics when available.
- Do not claim a test passed if it was not run.
- Do not invent FPS, GPU, memory, or compatibility results.
- State limitations when Claude Chat cannot access the local browser or repository.

## Severity
- Blocker: scene does not load, race cannot run, or core backend contract is broken.
- Critical: horse/rider visibly broken, race state incorrect, or severe rendering failure.
- Major: important camera, animation, UI, or performance defect.
- Minor: cosmetic issue with limited impact.

## Acceptance checks
- All critical flows have recorded test evidence.
- No unresolved blocker or critical defect remains at release review.
- Every reported defect includes steps to reproduce and expected/actual behavior.
- Performance claims include machine, browser, resolution, duration, and method.
- Backend protection rules are verified.
