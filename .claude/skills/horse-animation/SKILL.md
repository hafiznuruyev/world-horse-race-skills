---
name: horse-animation
description: Design and integrate believable equine locomotion, gallop cycles, footfall timing, transitions, acceleration, deceleration, and race-specific motion. Use for horse animation or movement realism tasks.
---

# Horse Animation

## Mission
Create believable horse locomotion for a real-time race. Animation must read as a living horse under load, not a sliding model with a looping leg cycle.

## Reference-first rule
Study the supplied animation video and the actual rig/animation clips. Separate observable reference facts from assumptions. A video is visual guidance, not automatically reusable motion-capture data.

## Motion requirements
- Support idle/ready, start/acceleration, sustained gallop, speed change, deceleration, and finish/recovery states as available in the rig.
- Maintain plausible limb phase relationships and hoof contact.
- Avoid foot sliding, floating hooves, knee snapping, sudden pose pops, and mechanical repetition.
- Coordinate spine, pelvis, shoulders, neck, head, ears, tail, and body mass with the gait.
- Add subtle secondary motion without exaggeration.
- Ensure motion amplitude and cadence respond coherently to speed.
- Preserve a stable root trajectory; do not let root animation fight code-driven race movement.

## Workflow
1. Inspect skeleton, clip names, frame rates, clip durations, root motion, and key poses.
2. Identify whether animation is in-place or includes root translation.
3. Preview all clips and identify usable ranges and transitions.
4. Choose a root-motion policy: animation-driven or simulation-driven. Do not mix them accidentally.
5. Build a state/transition plan with blend durations and interruption rules.
6. Synchronize gait cadence to movement speed where feasible.
7. Test at multiple speeds, on camera cuts, and during start/finish transitions.
8. Record known limitations if the rig lacks suitable clips.

## Equine realism checks
- Gallop should have a recognizable suspension phase and coherent landing sequence.
- Hooves should not visibly pass through the track.
- Body compression and extension should support the stride.
- Head/neck motion should be controlled, not rigid or excessively bobbing.
- Tail movement should be secondary and subtle.
- Avoid using a generic human walk/run cycle on a horse rig.

## Rider synchronization
Coordinate with the Jockey Rigging skill. Horse animation must not cause the rider to detach, float, penetrate the body, or lose rein/hand contact.

## Acceptance checks
- Each supported state transitions without visible popping.
- At representative slow, medium, and fast speeds, hoof sliding is not conspicuous in the reviewed camera views.
- Horse root movement is not double-applied.
- Rider remains attached and visually stable through the complete cycle.
- Start, sustained gallop, and finish are visually distinguishable.
