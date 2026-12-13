# Kan 11 Live player

A single-file web player for the Kan 11 live channel. Open `index.html` in a phone or desktop browser, or host it as a static page (for example with GitHub Pages) and add it to your home screen.

## Features

- Live HLS playback: native player on Safari / iPhone, hls.js (pinned version with an integrity hash) elsewhere
- Fullscreen, picture-in-picture and AirPlay through the browser's own controls
- Audio-only mode, lock-screen play/pause controls, screen kept awake while playing
- Automatic reconnect with growing delays, and a manual Reconnect button
- Editable stream address, saved in the browser

## Use it

1. Open `index.html` directly, or publish the repository with GitHub Pages
   (Settings, Pages, deploy from the `main` branch, root folder).
2. On a phone, use the browser's Share or menu button and choose Add to Home Screen.

## If the stream does not load

The default address is the public Kan 11 HLS feed. If it changes, open https://www.kan.org.il/live/
on a computer, open the developer tools, go to the Network tab, search for `m3u8`, and paste the
address into the player's Stream address box. The default is the `DEFAULT_URL` constant in `index.html`.

Some browsers block a page on another site from reading Kan's stream. The page then falls back to the
browser's native player where one exists (Safari, recent Chrome). If neither works, use the official page.

Kan may restrict some licensed programmes outside Israel.
