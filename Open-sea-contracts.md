# Open sea contracts

The open sea contracts let any Vintage Story mod read the wind, the sea and the waves, and get the water cut out of its hulls, **the same way whichever mods supply those things**, without referencing another mod's DLL.

The full specification is in the repository: [docs/open-sea-contracts.md](https://github.com/Temporal-Poets-Society/VS-Sea-mod/blob/main/docs/open-sea-contracts.md). It is a proposal: it has not yet been agreed with hoblin, the author of Rough Seas.

## How it works

Each role is one entry in `api.ObjectCache` (the game's shared dictionary, on each side) under `seacontracts:<role>`. The entry is a `Dictionary<string, object>` of named members: delegates over .NET base types, plus `owner`, `version`, `priority` and `revision`.

| Role | What it gives | Who provides it |
|---|---|---|
| `seacontracts:weather` | wind and prevailing wind (m/s), storms, rain | Earth on an Earth world; another mod elsewhere |
| `seacontracts:seastate` | wave height, period, direction, wind at the sea, shelter, surf, lee, current | Sea |
| `seacontracts:surface` | the wave clock, the wave trains at a place, the surface height, the pose of a hull on the water | Sea (the mod whose shader draws the swell) |
| `seacontracts:hulls` | register hulls to have water cut out of them; dry spaces | Sea (only the shader that draws the water can cut it) |

Rules every side keeps:

- **Only .NET base types cross a mod boundary.**
- **Priorities:** 100 for the world's owner, 50 for a mod's default, 0 for a fallback. A higher priority replaces a lower one, and producers check that they are still the owner before acting.
- **Units:** 1 block = 1 m; +X east, +Z south; directions point toward where something goes; wind in m/s.
- **Determinism (R5):** the same place and time give the same answer on the server and every client. This was checked in game on 7 November: `/sea probe` (server) and `.sea probe` (client) printed identical lines on open sea and at 21 of 21 fresh shore points.
- **Failure:** an exception, NaN or infinity counts as "no answer", and the consumer uses the fallback.

## Using Sea's waves from your mod

```csharp
if (api.ObjectCache.TryGetValue("seacontracts:surface", out var o) && o is Dictionary<string, object> surface
    && surface.TryGetValue("pose", out var p) && p is Func<double, double, double, double, double, (double, double, double, double)> pose)
{
    var (hold, lift, roll, pitch) = pose(x, z, yaw, length, beam);
    // hold 0..1: how much of the drawn swell is under the hull; lift in m; roll and pitch in radians
}
```

- **Simple boats** use `surface.pose`. It means the same as Rough Seas' `IDrawnSea.PoseOf`, so a boat written for his sea rides Sea's through a small adapter.
- **Ships with their own physics** read `surface.trains` (up to 24 trains: wave numbers, angular frequency, phase, amplitude) and `surface.seconds`.
- **Without a weather owner,** take the wind from `seastate.at` (`WindX`, `WindZ`) rather than vanilla's, so sails and waves agree.

## Keeping water out of a hull

On the client, call `hulls.register(id, () => records)`. Each hull record is a `double[]`: origin, still-water level, heading, footprint, pitch and roll slopes, dry flag and depth, flooding level, and optionally a 16-station width profile. Sea publishes `recordLength` = 163, so a mod can also send the detailed dry outline (4 levels × 32 stations). For the index table see section 8 of the spec.

Dry spaces (`registerDry`, both sides) stop underwater fog, tint and drowning inside a hull below the waterline.

## Who uses it

- **Ships** reads Sea through the contracts whenever Sea's own bridge isn't loaded. In game, a caravel running on the contracts alone was cut and kept dry exactly as through Sea's typed API. See the [Ships wiki](https://github.com/Temporal-Poets-Society/VS-Ships-mod/wiki).
- **Earth** publishes `seacontracts:weather` on a development branch, which has not been released yet.
- **Rough Seas** could provide or read any of the roles. That is up to its author.
