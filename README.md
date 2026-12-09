# Freckle Farm Dashboard
![Freckle Farm Dashboard screenshot](dashboard-screenshot.png)

A single-file HTML dashboard for **Freckle Farm**, a war-driving, LoRa, and electronics crew. Drop in your wardriving CSVs and logs and it turns them into stats and a live map of everything you've picked up.

**Live page:** https://big-jake44.github.io/freckle-farm-dashboard/

## What it does

- **Stats at a glance.** Glowing stat rings for Wi-Fi, Bluetooth, BLE, cell towers and Flock cameras.
- **Dark war-driving map.** A Leaflet 1.9.4 map with dark-filtered OpenStreetMap tiles. Each device type gets its own neon symbol, and nearby devices are grouped with marker clustering.
- **Show my location.** One tap puts a pulsing marker where you are (your browser will ask for permission).
- **Fullscreen map.** The button in the map's top-right corner expands it to fill the screen; tap again or press Esc to return.
- **.csv and .log uploads.** Load one or more wardriving CSVs or logs. Data is processed and saved only in your own browser (localStorage); nothing is uploaded anywhere, and it does not sync between devices.
- **Phone friendly.** Built to look right on iPhone and Android as well as desktop.

## The look

Dark industrial steampunk with a Celtic twist: Uncial-style lettering, brushed-nickel frames, brass knotwork and neon glows. The header logo is a neon-green Celtic trinity knot with brass Wi-Fi arcs, flanked by shamrock and triskelion medallions, and two punk-rock skeleton illustrations (a bagpiper in a tartan kilt and a guitarist) stand guard.

## Files

- `index.html` - the whole dashboard in one file, with all fonts, images and libraries embedded. Open it in any modern browser; no build step or server needed.
- `images/` - standalone copies of the artwork used on the page:
  - `freckle-farm-bagpiper-tartan.png`
  - `freckle-farm-guitarist.png`
  - `freckle-farm-logo-trinity-knot-wifi.webp`
  - `freckle-farm-corner-shamrock.webp`
  - `freckle-farm-corner-triskelion.webp`

## Credits

Map data (c) OpenStreetMap contributors. Map library: Leaflet and Leaflet.markercluster.

Mountain texture on the Freckle Farm challenge coin back (`images/Freckle_Farm_challenge_coin_back_v8.png`) adapted from ["Grand Tetons Panorama"](https://commons.wikimedia.org/wiki/File:Grand_Tetons_Panorama.jpg) by Little Mountain 5, via Wikimedia Commons, licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Cropped, recolored, and blended into the artwork. The coin artwork incorporating it is shared under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
