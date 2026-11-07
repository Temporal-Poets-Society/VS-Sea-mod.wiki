# Testing

## Offline

- **SeaTests** (`dotnet run --project tests/SeaTests -c Release`) covers the wind and sea state, the wave samples, shader injection, dry hulls and hull records (the detailed record read back is the typed clip field for field), coast tiles, surf, swash, currents, configs and the contracts.
- **Crest spray** (in SeaTests): the CPU's crest compression equals the drawn surface's Jacobian within 6 × 10⁻⁸, and spray crests cover 1.5% of the sea at force 4, 9.3% at 8 and 9.8% at 12.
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
| Crest spray at force 12, with rain | spray visible on the breaking crests, 60 fps (frame time 16.6 ms, 95th percentile 17.5 ms) |
| A boat on the contracts alone (Ships with its Sea bridge switched off) | hull cut and deck dry, as through the typed API; the sails take Sea's wind |

**Found and fixed by the test:** the server worked out a stretch of coast only once something asked about that exact spot. Until then it answered "open sea" at a beach where the client already drew surf. The server now keeps the coast map worked out within 128 blocks of every player (decision SEA-D68).

**Why the drawn-water gap measured 0:** Sea draws the open sea from the camera's wave trains. With a uniform wind every place has the same trains, so the gap can only appear where the wind varies across the map, as on an Earth world.

## Not yet checked

- Multiplayer: a dedicated server with two clients.
- An Earth world, with Earth providing the weather through the contracts, and the drawn-water gap there.
- Rough Seas installed alongside.
