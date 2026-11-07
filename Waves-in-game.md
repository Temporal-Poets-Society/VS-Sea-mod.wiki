# Waves in game

All shots are from Sea 0.6.0-pre.1 with Ships 0.1.1, taken on 7 November 2026 on an automated test bench (the game driven by the AgentBridge test mod). It was noon, and the wind was fixed with `/sea setwind W <strength> 0 built`. The `built` flag brings the sea fully up at once, as after a day of that wind. The camera hovers over open sea about 8 blocks above the water, looking north-east across the waves.

The wind strength is in vanilla's unit (1.0 = 25 m/s). The Beaufort force is what `/sea` reports.

## Force 2: light breeze (0.1, 2.5 m/s)

![Open sea at force 2: nearly flat water with faint ripples](images/open-sea-force2.jpg)

Long, low swell with fine ripples. The sky's reflection is almost unbroken.

## Force 4: moderate breeze (0.3, 7.5 m/s)

![Open sea at force 4: small regular waves](images/open-sea-force4.jpg)

Small waves run downwind (left to right), with the first glints on their faces.

## Force 8: gale (0.7, 17.5 m/s)

![Open sea at force 8: long crests and streaks](images/open-sea-force8.jpg)

Longer, higher waves. Crest foam starts to show, and the surface breaks into streaks along the wind.

## Force 11: violent storm (1.2, 30 m/s)

![Open sea at force 11 seen from higher up: big swells, spray in the foreground](images/open-sea-force11.jpg)

Taken from 18 blocks up so the swells fit in the frame. Big swells roll through. This shot is from before storm seas were made steeper the same day: at force 11 the waves are now a little shorter for their height. Under a bright sky and without spray it hardly looks like a storm; see [[Rough sea|Rough-sea]] for force 12 with storm weather, the steeper sea and crest spray.

## What decides the waves

- **The wind of the past hours, not of this moment.** A sudden gale takes about 3 game hours to raise its sea (unless `built`), and the sea dies down slowly afterwards.
- **Steeper in a storm.** Up to a gale the sea is about 30 times as long as it is high; in stronger winds it gets steeper, down to 18 times at force 12.
- **A spectrum, not one wave.** There are 414 wave trains (23 lengths × 18 directions); each place rides the strongest 24 of them.
- **The same on every side.** The server and every client work out the sea from the game time and the wind. Apart from a clock, nothing about the waves is sent while playing.
- **The weather comes from elsewhere.** With Earth installed, Earth's storms and seasons drive the wind. Without Earth, Sea follows a steady wind set in `sea.json` (`SeaWindFrom`, `SeaWindStrength`). Any mod can provide the weather through the [[open sea contracts|Open-sea-contracts]].
