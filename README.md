# Kan Live player

A single-file web player for Kan's live TV channels and radio stations, with a timeline that goes back up to two hours. Open `index.html` in a phone or desktop browser, or use it as a static page (GitHub Pages) and add it to your home screen.

## Stations

Buttons in the header switch between four TV channels (Kan 11, Kan 11 with subtitles, Makan 33, Kan Educational) and eight radio stations (Reshet Bet, Gimmel, 88FM, Tarbut, Reka, Kol HaMusica, Makan radio, Moreshet).

To add a station, add one line to the `STATIONS` list near the top of the script in `index.html`.

## Timeline

The bar under the picture shows the broadcast clock time at the playback position, how far behind live you are, and the earliest time you can go back to. Drag it left to go back, use the −15 min, −30 min, −1 hour and −2 hours buttons, and press **Go live** to return.

The rewind comes from Kan's own servers: the stream addresses carry `dvr=7200000`, which asks for a 2-hour window (the number is milliseconds). Without that parameter Kan's streams keep only about 30 seconds. Nothing is recorded on your device or by this page.

- TV channels use HLS (hls.js, or the native player on iPhone and Mac).
- Radio stations use DASH, played with dash.js, which is loaded only when a radio station is selected.
- Reshet Bet and 88FM fall back to a plain live MP3 (no rewind) if the browser cannot play DASH.

## Other features

Fullscreen, picture-in-picture (TV), audio-only mode (TV), lock-screen play/pause and previous/next station,
screen kept awake while watching TV, automatic reconnect with growing delays, and an editable stream address per station (saved in the browser).

## Use it

1. Open `index.html` directly, or publish the repository with GitHub Pages
   (Settings, Pages, deploy from the `main` branch, root folder).
2. On a phone, use the browser's Share or menu button and choose Add to Home Screen.

## If a station does not load

Open https://www.kan.org.il/live/ on a computer, open the developer tools, go to the Network tab, search for `livx`, and paste the address into the player's "Stream address for this station" box. The built-in addresses are in the `STATIONS` list in `index.html`.

Kan may restrict some licensed programmes outside Israel.
