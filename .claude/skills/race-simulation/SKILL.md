---
name: race-simulation
description: Implement and validate horse race movement, lane behavior, speed variation, overtaking, start/finish flow, scoring display synchronization, and safe integration with the existing race API.
---

# Race Simulation

## Mission
Make the race movement feel competitive and coherent while preserving the existing backend as the authority for race state, scoring, and results.

## Locked business rules — do not alter without owner approval
- 15 active countries.
- 5 continuous rounds of 60 seconds each; total race duration 300 seconds.
- Client timer counts down to zero; server records elapsed duration as 300 seconds at completion.
- Country with the highest total points after round 5 wins.
- All-time leaderboard ranks countries by completed race wins, with total accumulated points as tie-breaker.
- 45 unique gift mappings: 3 per active country, scoring 1, 100, and 500 points.
- Existing Node.js/Express/Socket.IO/SQLite backend and API contracts must be preserved.

## Safety boundary
- Do not modify backend source, SQLite schema/data, gift mappings, scoring, race manager, endpoints, or leaderboard behavior without explicit owner authorization.
- Treat the server as the source of truth for race state and points.
- Do not create a second independent scoring authority in the client.

## Workflow
1. Inspect current API events, payloads, and client integration before coding.
2. Separate visual motion simulation from authoritative race state and scoring.
3. Define track coordinates, lane occupancy, speed model, and overtaking constraints.
4. Avoid impossible instantaneous lane changes, teleporting, or position jumps.
5. Ensure visual movement remains synchronized with server round/timer state.
6. Handle reconnects, delayed events, missing updates, and completed/cancelled states.
7. Test edge cases and report any backend dependency without changing it.

## Motion design
- Use smooth acceleration/deceleration curves and bounded variation.
- Overtakes should be legible and physically plausible.
- Prevent horse overlap and lane collisions.
- Preserve a stable forward direction and consistent world scale.
- Separate cosmetic randomness from point totals and winner determination.

## Acceptance checks
- Client displays the server's race state and scores without inventing authoritative values.
- Timer behavior matches the locked 300-second rule.
- Overtakes are smooth and do not cause mesh collisions or teleporting.
- Race completion and winner display match server results.
- Backend files and database remain unchanged unless explicit permission is granted.
