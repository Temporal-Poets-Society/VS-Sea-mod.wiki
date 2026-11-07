# Rough sea

A force 12 storm from the west (`/sea setwind W 1.5 0 built`), at noon, on 7 November 2026. A storm at sea comes with storm weather. Earth provides that on an Earth world; on this test world it was set by hand with `/weather set cumulonimbusrf` and `/weather setprecip 0.6`. Sea itself draws only the water.

## Crest spray

![A big swell crest running across the view in rain, with spray coming off its face](images/storm-crest-spray.jpg)

Seen from 4 blocks above the water. A swell 5.5 blocks high (significant height) and 165 blocks long rolls through, and the wind tears spray off its breaking crest.

From about Beaufort 5 the wind throws spray off the breaking crests near you, and from a gale (force 8) it also blows spindrift low and fast downwind.

- **Which crests:** Sea finds them the way its water shader finds its whitecaps, from how sharply the drawn surface bunches up at a crest and how high the crest stands above the long waves' mean. The spray's gate is wider than the whitecaps', because wind tears spray off a crest before it whitens. It covers about 10% of the sea from force 6 up.
- **How many:** the wind's whitecap coverage decides what share of those crests throw spray: almost none at force 5, all of them at force 12.
- **Cost:** at most 160 particles a tick, within 48 blocks of you. At force 12 the game held 60 fps.
- **Where:** open sea only. Surf on beaches throws its own spray ([[Coasts]]).
- **Off:** `.sea foam off` turns off the foam and both kinds of spray on your client.

## From above

![The storm sea from 14 blocks up: long streaked crests and spray on the near crest](images/storm-from-above.jpg)

## Downwind

![Looking downwind in the storm: streaked water toward an island](images/storm-downwind.jpg)

## A ship in it

![The caravel from abeam in the force 12 storm, heeled and pitching](images/storm-caravel-beam.jpg)

![The caravel seen from astern, rolling in the swell](images/storm-caravel-astern.jpg)

Ships' caravel in the same storm. She heels in the wind and pitches and rolls with the swell, as worked out by Ships' own ship physics from Sea's wave trains.

## What is not stormy yet

In a stronger wind Sea's waves grow taller and longer, but keep their shape: crest sharpness hardly changes past force 6. A real storm sea is also steeper and more broken, with wide streaks of foam. That is a question for Sea's wave spectrum, and is not changed here.
