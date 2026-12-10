---
name: environment-design
description: Build a convincing horse-racing venue including track geometry, turf or dirt, rails, grandstands, crowd, signage, flags, and environmental composition. Use for stadium and track design tasks.
---

# Environment Design

## Mission
Create a believable racecourse that supports the race action and broadcast camera system. The track and stadium should feel designed for a real event, not like disconnected decorative props.

## Inputs
- Stadium/track reference images or video.
- Track shape, lane count, race direction, and approximate dimensions if known.
- Target camera positions and portrait framing requirements.
- Performance budget and target hardware when known.

## Workflow
1. Inspect existing scene geometry and coordinate conventions before adding objects.
2. Establish track centerline, width, lane spacing, start/finish line, rails, and camera sightlines.
3. Choose turf/dirt material treatment based on reference; avoid flat repetitive textures.
4. Build stadium layers: track edge, safety rails, infield, stands, crowd, lighting, signage.
5. Add country flags and sponsor-style visual elements only from approved assets or user-provided designs.
6. Use repeated geometry efficiently through instancing or merged static meshes where appropriate.
7. Add depth cues and visual variation without competing with the horses.
8. Validate from every planned camera, especially the vertical live view.

## Art direction
- Track surface must read clearly under changing light.
- Rails and lane markers must communicate the race layout.
- Grandstands should provide scale and event atmosphere.
- Crowd detail should be distributed efficiently; avoid expensive individually animated spectators unless justified.
- Avoid visual clutter behind country labels and score UI.
- Use consistent material roughness, lighting response, and scale.

## Acceptance checks
- Track boundaries and lanes are unambiguous from all race cameras.
- Start and finish areas are visually identifiable.
- No major environment object intersects the race path or blocks the horses.
- Stadium composition reads as one coherent venue.
- Repeated props use an efficient rendering strategy.
