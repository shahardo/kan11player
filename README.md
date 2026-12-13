# Kan Live player

A single-file web player for Kan's live channels. Open `index.html` in a phone or desktop browser, or host it as a static page (for example with GitHub Pages) and add it to your home screen.

## Stations

Buttons in the header switch between:

| Button | Station | Type |
|---|---|---|
| כאן 11 | Kan 11 | TV (HLS) |
| מכאן 33 | Makan 33 | TV (HLS) |
| רשת ב׳ | Reshet Bet (Kan Bet) | Radio (MP3) |
| כאן 88 | 88FM | Radio (MP3) |
| כאן גימל | Kan Gimmel | Radio (HLS) |

To add a station, add one line to the `STATIONS` list near the top of the script in `index.html`
(`type` is `'hls'` for `.m3u8` addresses and `'mp3'` for plain MP3 streams).

## Timeline

The bar under the picture shows the clock time at the playback position, how far behind live you are, and the earliest time you can go back to. Drag it left to go back, and press **Go live** to return.

- TV and Gimmel use the rewind window that the stream itself provides. How far back you can go depends on Kan's server.
- Reshet Bet and 88FM are plain MP3 streams with no history on the server, so the page keeps the last 20 minutes it has received in memory. You can rewind to the moment you tuned in, up to 20 minutes.
- Where a browser is not allowed to read a stream directly, the station still plays live but the timeline is disabled and the page says so.

## Other features

Fullscreen, picture-in-picture (TV), audio-only mode (TV), lock-screen play/pause and previous/next station,
screen kept awake while watching TV, automatic reconnect with growing delays, and an editable stream address per station (saved in the browser).

## Use it

1. Open `index.html` directly, or publish the repository with GitHub Pages
   (Settings, Pages, deploy from the `main` branch, root folder).
2. On a phone, use the browser's Share or menu button and choose Add to Home Screen.

## If a station does not load

Open https://www.kan.org.il/live/ on a computer, open the developer tools, go to the Network tab, search for `m3u8` or `mp3`, and paste the address into the player's "Stream address for this station" box. The built-in addresses are in the `STATIONS` list in `index.html`.

Kan may restrict some licensed programmes outside Israel.
