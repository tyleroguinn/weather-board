# Weather board

The local weather on a split-flap board, like a station departures sign. Only the letters that change flip.

- **Departures:** the weather now, the next 12 hours and the next five days. Tap any row to flip the board to its details; tap the bottom row to refresh.
- **Delays:** US National Weather Service alerts flip in as red rows. Outside the US the board says alerts cover the US only.
- **Platforms:** save up to six towns, reorder them, and swipe the board left or right to move between them. They're kept only in your own browser.
- **At a glance:** when rain starts or stops, warmer or colder than yesterday, sunset or sunrise countdown, air quality and UV, what to take (with a hat, scarf and gloves below 35°F), and the moon after dark, when the board also switches to a night look.
- **App:** add it to your Home Screen to open it full screen; it opens offline with the last weather it had. Keep screen on turns it into a station display where the browser supports it.
- **Fits the screen:** one narrow panel on a phone held upright, one wider panel on a tablet, and two panels side by side on a laptop or a phone turned sideways.
- **Choices:** °F or °C, a Share button, and a flap sound that starts on, with a "Tap to board" screen so the first flips are heard (phones block sound before a tap). Reduced motion swaps flips for plain changes.
- On a keyboard: Enter opens a row, the arrow keys move, Escape goes back, and the number keys pick a platform.

Until you search or use your location, it shows New York.

Weather, air quality and town search by [Open-Meteo.com](https://open-meteo.com/) (no key needed). In the US, temperatures use NOAA’s National Blend of Models through Open-Meteo, so they line up with the Weather Service. Alerts from the [National Weather Service](https://www.weather.gov/documentation/services-web-api).

It's a static site (`index.html`, a manifest, icons and a small offline helper) with no build step, made to run on GitHub Pages.
