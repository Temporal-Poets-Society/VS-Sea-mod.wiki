# Coasts

Near land, Sea reads the blocks under and around the water into a coast map (32-block tiles, worked out in the background) and changes the waves to match.

## The lee of land

![A cove in a force 10 storm: rough open sea outside, calm water inside the sheltered cove](images/cove-lee-storm.jpg)

A force 10 wind from the north-west, seen from above a sheltered cove. The open sea beyond the sea stacks is rough, while the water behind the headland stays nearly flat.

For every column, the coast map looks upwind in 8 directions for land and lets less of the sea through the nearer the land is. Swell bends in behind islands by that share. The wind's own short sea comes back with the fetch, the stretch of open water it has to grow over: short waves come back first, longer ones further out.

![A small cove with two grassy islets and calm, clear shallows](images/cove-lee-islets.jpg)

A cove behind two islets. The shallows inside are calm and clear, while the sea outside them moves.

## Surf

- **Shoaling and refraction.** Over shallow water the swell turns until its crests run along the beach. It grows as the water shallows, up to the height the depth allows (significant height at most 0.6 × depth).
- **Breakers.** The waves steepen into a peaked crest with a steep face toward the shore. Breaking surf draws whitewater and throws spray.
- **Crests reach the shore at an angle,** one stretch of beach after another, not everywhere at once.
- **Reflection.** Cliffs, sea walls and steep rocky shores throw waves back. In front of a wall the water stands up and down in place.

On gently sloping coasts the surf zone is narrow, which makes it hard to see from a distance. On the test world's marshy shores the breaking band was only about 8 blocks wide at the waterline (`.sea coast`: breaking 1.0, whitewater 0.2 at 1.9 blocks deep). Exposed sandy beaches facing the wind show surf best.

## Swash and currents

- **Swash.** Each wave runs up the beach as a thin sheet with a white front, as high as Stockdon's run-up formula gives for that stretch. The sand stays dark and wet for a few seconds.
- **Longshore current.** Waves breaking at an angle drive water along the beach (Komar 1979).
- **Rip channels.** The water piled up on the beach runs back out to sea through rip channels. They sit at fixed places along gentle sandy beaches, on average about 250 blocks apart. Over a rip the breakers have a gap.
- **Things afloat drift.** Rafts, sailboats, Ships' rowing boats and ships move with the current.

## It follows the blocks

If you dig a channel or build a pier or a sea wall, Sea scans the chunk again and reworks the tiles that see it. `.sea coast` shows what the coast map costs. On the test bench that was about 0.9 ms per column scan on the main thread and about 7 ms per tile in the background.
