# Weather board

The local weather on a split-flap board, like a station departures sign. It shows the weather now, the next six hours and the next five days, and only the letters that change flip.

- Use your location or search for any town. Until you do, it shows New York. Your choice is kept only in your own browser.
- Tap an hour or a day to flip the board to its details. On a keyboard, Enter opens, the arrow keys move, Escape goes back.
- Refreshes every 15 minutes while open. Optional flap sound.

Weather data by [Open-Meteo.com](https://open-meteo.com/) (no key needed). Town search uses Open-Meteo's geocoding.

It's one static `index.html` with no build step, made to run on GitHub Pages.
