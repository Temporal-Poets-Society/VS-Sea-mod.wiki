# Sea

**Sea** is a [Vintage Story](https://www.vintagestory.at/) 1.22 mod that replaces vanilla's random water bumps with a sea that follows the wind. Waves travel downwind, build up and die down with the wind of the past hours, bend around islands, slow and steepen over shallows, and break on beaches. Every client and the server compute the same sea, so ships can ride it in multiplayer.

Sea was made for the [Earth](https://mods.vintagestory.at/earth) world mod, which supplies the weather, but it also works on its own with a steady configured wind.

## Status

- **Released:** 0.5.2 (ModDB).
- **This repository's `main`:** 0.6.0-pre.1, a development build. It adds waves on beaches, the lee of land, rip currents, swash, reflection, steeper storm seas and spray off breaking crests, plus the **open sea contracts**. The contracts let other mods read the sea and keep water out of their hulls without depending on Sea's DLL.
- **Tested in game on 7 November 2026** on a singleplayer test bench. Server and client give identical answers at sea and at the shore, and the frame rate holds at the 60 fps cap. Still to check: multiplayer with two clients, Earth worlds, and Rough Seas installed alongside.

## Pages

- [[Waves in game|Waves-in-game]]: screenshots from calm to storm.
- [[Rough sea|Rough-sea]]: a force 12 storm, its steeper sea, crest spray and a ship in it.
- [[Coasts]]: the lee of land, surf, swash and currents.
- [[Open sea contracts|Open-sea-contracts]]: for mod authors who want their boats on Sea's water.
- [[Commands]]: chat commands and diagnostics.
- [[Testing]]: how the mod is checked, offline and in game.

## Related

- [Ships](https://github.com/Temporal-Poets-Society/VS-Ships-mod): sailing ships that ride Sea's waves. Ships also runs without Sea, through the contracts.
- License: GPL-3.0. The contract text itself is meant to be free for any mod to implement.
