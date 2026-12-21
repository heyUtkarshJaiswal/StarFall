# StarFall
A retro-inspired browser-based arcade shooter built with HTML, CSS and JavaScript, featuring descending alien fleets, destructible shields, progressive difficulty, sound effects and persistent high scores.

## Play locally

Download and extract the repository ZIP, then open `index.html` in a modern browser. No installation or build step is required.

## Controls

| Action | Keyboard |
| --- | --- |
| Start or retry | Enter |
| Move | Left and right arrows or A and D |
| Fire continuously | Hold Space |
| Pause or resume | P |
| Restart | R |
| Toggle sound | M |

On touchscreens, hold a direction and **Fire** together.

## How to survive

The fleet descends once per second. A direct collision or a breach of the bottom line ends the run, even if you have lives left. Each enemy shot costs one life.

Each shield tile absorbs two hits from either side. Shoot through gaps to keep your cover intact. Clear the fleet to restore shields and advance to a faster wave. Remaining lives carry over.

Ships award 40, 30, 20 and 10 points from the top row down. Clearing a wave earns an additional 100 points times the wave number.

## Implementation

All code lives in [index.html](index.html). The game draws ships and particles with Canvas 2D, synthesizes sounds with Web Audio, and saves the high score and mute preference in browser local storage when available.
