# Testing

## Offline

- **SeaTests** (`dotnet run --project tests/SeaTests -c Release`) covers the wind and sea state, the wave samples, shader injection, dry hulls and hull records (the detailed record read back is the typed clip field for field), coast tiles, surf, swash, currents, configs and the contracts.
- **Storm steepness** (in SeaTests): wavelength over height is 30 up to a gale, 27.6 at force 10 and 18 at force 12 (5.5 high, 99 long, every 8 s), also with `StormHeightScale` 2.2. The storm-eased whitecap gate whitens 25 of 400 test places at force 12 (the calm gate 4), and sheltered water none.
- **Crest spray** (in SeaTests): the CPU's crest compression equals the drawn surface's Jacobian within 8 × 10⁻⁸. Spray found on a breaking crest is climbed to the crest's top (within 0.000 blocks) and travels at the leading wave train's speed (11.9 blocks a second at force 12).
- **Ships on the steeper sea:** Ships' wave-sway, wave-trains, sea-coast and sea-bridge test groups pass, including the storm roll-resonance and yaw-jitter checks.
- **ShaderCheck** (`dotnet run -c Release --project tests/ShaderCheck`) compiles the edited water shaders on the local GPU and renders a beach with an island and rip channels. On that beach the GPU and CPU surf positions agree within 2.1 × 10⁻⁵ blocks.
- **Ships' server self-test `sea-contracts`** runs Ships with the real Sea on a dedicated server. At 421 open-sea places the contract readings equal Sea's typed API exactly: trains, height, shelter, pose, current and sea state.

## In game, 7 November 2026

The game ran on an automated test bench: a separate Vintage Story data folder, driven by the AgentBridge test mod through a local port, in singleplayer with one client.

| Check | Result |
|---|---|
| Server vs client answers (`/sea probe` vs `.sea probe`) | identical on open sea and at 21 of 21 fresh shore points, after one fix (below) |
| Drawn water vs per-place answer (`.sea drawn`) | 0.0000 m apart out to 512 blocks, also at force 11 |
| Frame rate | about 60 fps (the cap) at open sea, at the shore and aboard a ship |
| Coast map cost | column scans about 0.9 ms each on the main thread; tile solves about 7 ms each in the background, the longest 28 ms |
| Crest spray at force 12, with rain | spray on the breaking crests' tips, moving with them; 59 fps with the spray at its limit of 1200 particles a tick (frame time 16.9 ms, 95th percentile 17.6 ms) |
| A boat on the contracts alone (Ships with its Sea bridge switched off) | hull cut and deck dry, as through the typed API; the sails take Sea's wind |

**Found and fixed by the test:** the server worked out a stretch of coast only once something asked about that exact spot. Until then it answered "open sea" at a beach where the client already drew surf. The server now keeps the coast map worked out within 128 blocks of every player (decision SEA-D68).

**Why the drawn-water gap measured 0:** Sea draws the open sea from the camera's wave trains. With a uniform wind every place has the same trains, so the gap can only appear where the wind varies across the map, as on an Earth world.

## Not yet checked

- Multiplayer: a dedicated server with two clients.
- An Earth world, with Earth providing the weather through the contracts, and the drawn-water gap there.
- Rough Seas installed alongside.
