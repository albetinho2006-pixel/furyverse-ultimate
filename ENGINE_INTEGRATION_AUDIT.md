# FURYVERSE engine integration audit

Date: 2027-01-01

## Decision

The imported mk.js source is preserved under `vendor/` with MIT attribution. It is **not wired into the live game yet**. The current `index.html` prototype remains the active playable entry point.

## What the audit found

- Upstream README describes Basic (CPU-style), Multiplayer (two players on one computer), and Network modes.
- The engine is a 2013-era monolithic JavaScript implementation.
- Fighter identity is hard-coded: `mk.fighters.list` only accepts `subzero` and `kano`. FURYVERSE cannot safely introduce original fighter names without modifying the engine.
- The engine loads fighter and arena image states through its own asset paths. The upstream sample page refers to Mortal Kombat character names. Those images and character designs are not being copied into this project.
- The original network sample relies on a Node server and Socket.IO 0.9. The server package also specifies Express 3. These dependencies are obsolete and must not be exposed as a public multiplayer service without a security and compatibility redesign.
- `movement.js` is a webcam gesture-recognition experiment, not required for ordinary keyboard/touch combat. It is retained only as a separately attributed upstream file and is not loaded by the game.
- The MIT attribution is recorded in `THIRD_PARTY_NOTICES.md`.

## Integration strategy

1. Keep the current original Canvas game as the stable playable prototype.
2. Treat mk.js as a reference/experimental engine until its rendering, asset loading, and input layers are separated.
3. Do not copy upstream character images, names, audio, or arena artwork into commercial builds without independent rights verification.
4. Build FURYVERSE-owned fighter definitions, animations, hitboxes, input mapping, and combat rules.
5. Replace the legacy network server with a maintained, secured room/signalling architecture before enabling online play.
6. Add automated syntax and browser checks before claiming integration complete.

## Current status

Audit complete. No third-party engine has been activated in the live game. No browser or phone test has been performed in this step.
