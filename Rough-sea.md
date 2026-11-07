# Rough sea

A force 12 storm from the west (`/sea setwind W 1.5 0 built`), at noon, on 7 November 2026. A storm at sea comes with storm weather. Earth provides that on an Earth world; on this test world it was set by hand with `/weather set cumulonimbusrf` and `/weather setprecip 0.6`. Sea itself draws only the water.

## A storm sea is steeper

![A steep storm crest close by, with spray bursting off its tip](images/storm-crest-spray.jpg)

Seen from 2 blocks above the water. The swell is 5.5 blocks high (significant height), 99 blocks long and comes every 8 seconds. Spray bursts off the breaking tip of the crest.

A gale's sea is about 30 times as long as it is high. Stronger winds make it steeper, down to 18 times at force 12, as a young storm sea is. Before this change a force 12 sea was a gale's sea made bigger (165 blocks long, every 10.3 s). Taller storms chosen with `StormHeightScale` keep the same steepness.

In a storm the whitecaps also break more easily: lower and less sharpened crests whiten, and the foam lingers a little longer behind them. Sheltered water still never whitens.

## Crest spray

![A breaking crest seen from above, with a fine mist of spray over its foam](images/storm-spray-mist.jpg)

From about Beaufort 5 the wind throws spray off the breaking crests near you, and from a gale (force 8) it also tears spindrift off the whitened tips and blows it low downwind.

- **Which crests:** Sea finds them the way its water shader finds its whitecaps, from how sharply the drawn surface bunches up at a crest and how high the crest stands above the long waves' mean. Mostly the crests the shader whitens throw spray, and a little comes off crests only sharpened. The wind's whitecap coverage decides what share of them throw it: almost none at force 5, all of them at force 12.
- **Where on the wave:** only a crest or its rising front, never the back of a wave that has passed. Each spray starts at the very tip of the crest as a thin curtain along it.
- **Moving with the crest:** the spray travels at the crest's own speed (about 12 blocks a second in a force 12 storm), so it stays on the breaking crest instead of being left behind.
- **Fine droplets:** many tiny droplets, sized by their distance from you, so they look the same few pixels near and far. Vanilla's particles are hard-edged squares, so large ones would look like confetti.
- **Cost:** at most 1200 particles a tick, within 40 blocks of you. At force 12 the game held 59 fps with the spray at its limit.
- **Where:** open sea only. Surf on beaches throws its own spray ([[Coasts]]).
- **Off:** `.sea foam off` turns off the foam and both kinds of spray on your client.

From far off the mist is faint, and it comes and goes as crests break. A soft, solid plume would need Sea's own particle renderer.

## From above

![The storm sea from 9 blocks up: steep crests with foam, one breaking on the left](images/storm-from-above.jpg)

## Low over the water

![Low over the storm sea: a steep crest with foam streaks running off it](images/storm-low.jpg)

## A ship in it

![The caravel in the force 12 storm, heeled, on rough streaked water](images/storm-caravel-beam.jpg)

![The caravel riding up a steep crest](images/storm-caravel-crest.jpg)

Ships' caravel in the same storm. She heels in the wind and pitches and rolls with the swell, as worked out by Ships' own ship physics from Sea's wave trains. Ships' wave tests (roll resonance, yaw jitter, the drawn surf) still pass on the steeper storm sea.
