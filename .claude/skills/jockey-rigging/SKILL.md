---
name: jockey-rigging
description: Fit, rig, attach, and synchronize a jockey model to a horse, including saddle alignment, rider pose, hands, reins, feet, and animation retargeting. Use when integrating or correcting the jockey.
---

# Jockey Rigging

## Mission
Make the jockey look physically mounted on and dynamically connected to the horse. The rider must not appear to float, slide, face backward, or intersect the horse.

## Inputs
- Horse and jockey model(s), skeletons, animation clips, and textures.
- Side, front, rear, and three-quarter reference views where possible.
- Video showing the intended riding posture and movement.

## Fit and rig workflow
1. Inspect horse and rider hierarchies, skeletons, bind poses, units, axes, and animation clips.
2. Identify saddle/seat reference point and horse local coordinate system.
3. Establish rider root, pelvis, torso, head, hand, knee, ankle, and foot landmarks.
4. Align pelvis to saddle; set torso lean appropriate to racing posture.
5. Place knees against the horse's sides and feet in plausible stirrup positions.
6. Align hands with reins/neck position where the model supports it.
7. Determine attachment strategy: shared rig, retargeted animation, constrained rider root, or parented transform with corrective pose.
8. Test the complete horse gait, not only a static pose.
9. Check all camera angles and adjust only after documenting the coordinate convention.

## Non-negotiable visual checks
- Rider faces the horse's forward direction.
- Pelvis is seated at the saddle, not above it or buried inside the horse.
- Legs contact the horse naturally; feet do not pass through the belly.
- Hands remain plausibly positioned; reins do not visibly detach if present.
- Rider follows horse pitch, roll, and vertical motion without lag or independent drifting.
- No visible mesh penetration in normal broadcast camera views.

## Avoid
- Randomly changing offsets without recording the coordinate basis.
- Applying rotations in the wrong local/world space.
- Scaling the rider until proportions become implausible.
- Parenting the rider to a moving bone without checking inherited transforms.
- Treating a static screenshot as proof of correct rigging.

## Acceptance checks
- Rider orientation and seat alignment pass front, side, rear, and three-quarter review.
- During at least one full gallop cycle, rider remains attached with no obvious sliding or floating.
- No major mesh penetration is visible in the intended broadcast cameras.
- All corrective transforms are documented and reversible.
