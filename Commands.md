# Commands

Commands with a slash run on the server. Commands with a dot run only on your own client.

## Wind

- `/sea`: the wind and waves where you stand, your latitude, and where the wind comes from.
- `/sea setwind <from> <strength> [game hours] [built]` (admins): fix the wind everywhere for the sea and ships.
  - `from` is a compass point (`N`, `NE`, `SSW`…) or degrees.
  - `strength` is in vanilla's unit: 1.0 = 25 m/s. For example, 0.3 is force 4, 0.7 force 8 and 1.2 force 11.
  - With game hours `0` the wind stays fixed until `/sea clearwind`.
  - `built` brings the sea fully up at once. Without it, the sea builds over about 3 game hours.
  - Example: `/sea setwind E 1.5 0 built`.
  - A fixed wind is saved with the world.
- `/sea clearwind` (admins): go back to the weather. The sea the fixed wind raised dies down over the next game hours.

## Diagnostics

- `.sea`: what Sea is doing on your client. It shows where the wind comes from, the wind it sees and the wind vanilla sees, the sea state, the drawn waves and the wave clock. It also shows whether the water shader code went in, how many hulls are kept dry, and which patches are active.
- `.sea coast`: the coast where you stand. It shows the depth, the wave travel time from the shore, the share of the sea that gets past the land, the shore's distance and steepness, the share of waves thrown back, breaking, whitewater, the current and any rip channel. It also shows what the coast map has cost.
- `/sea probe [x] [z] [t]` and `.sea probe [x] [z] [t]`: what the open sea contracts answer at a place and wave time, as one line: height, shelter, the pose of a 30 × 8 block hull, and the number of trains and their summed amplitude. With the same arguments the server and the client must print the same line.
- `.sea drawn`: how far the drawn water (the camera's waves) is from the per-place answer, from 0 to 512 blocks around you in 16 directions.

## Look

- `.sea night <0–4>`, `.sea sky <0–4>`, `.sea glint <0–4>`: tune the night light, the sky reflection and the sun and moon glint on your client until you leave the world. `.sea reset` restores the defaults from `sea.json`.
- `.sea foam all|wind|off`: show or hide breaking-wave crest foam on your client.
