# Exposed — your year on film

Spotify Wrapped, but for film photography. Type in your year of analog shooting and get up to ten Instagram Story slides (1080×1920) in a bold retro film-box style, ready to download as PNGs.

**Live site:** [exposedfilm.me](https://exposedfilm.me)

![Exposed preview](og.png)

## What it does

- **Exposed tab:** add the cameras, film, labs and places from your year, plus an optional fav shot and biggest miss. The slides update as you type, and you can remove any slide you don't want.
- **Two sizes:** download your slides as Stories (9:16) or as a feed carousel (3:4).
- **Film log tab:** log each roll, sheet or instant pack as you shoot it: format, date, stock, ISO, film type, frames, camera, lab, place, shop, status and notes. At the end of the year, one button fills in the Exposed tab from your log.
- **Any format:** 110, APS, half-frame, 126, disposables, 35mm, 127, 120, 220, 620, Instax Mini, Square and Wide, Polaroid, peel-apart, 4×5, 5×7, 8×10, Super 8, 16mm, plus your own custom formats.
- **Any film type:** colour negative, slide (E-6), black and white, infrared, redscale, cine (ECN-2) and experimental. Typing a known stock sets its type and ISO.
- **Backups:** download your film log as a JSON backup or CSV, and import it again on another device.
- **Light and dark mode**, and UK or US spelling on the slides.

## Privacy

Everything runs in your browser. Your numbers, photos and film log are saved in your browser's local storage and are never uploaded anywhere. The only outside requests are optional name suggestions while you type: places and photo labs come from [Photon](https://photon.komoot.io) (OpenStreetMap), and cameras from [Wikidata](https://www.wikidata.org). Only the text you're typing is sent.

## Run it yourself

It's one static page with no build step and no dependencies to install.

1. Download or clone this repository.
2. Serve the folder with any static web server, for example `python3 -m http.server` and then open `http://localhost:8000`. Opening `index.html` straight from your disk mostly works too, but downloads work best from a server.

To put your own copy online, drag the folder onto [Netlify Drop](https://app.netlify.com/drop), or connect this repository to Netlify, GitHub Pages or any static host. If you host your own copy, change the address in `robots.txt`, `sitemap.xml` and the `canonical` and `og:` tags in `index.html`.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: page, styles, slide templates and scripts |
| `vendor/` | [html-to-image](https://github.com/bubkoo/html-to-image) (MIT) for turning slides into PNGs, and [JSZip](https://github.com/Stuk/jszip) (MIT or GPLv3) for the zip download |
| `fonts/` | [Archivo](https://github.com/Omnibus-Type/Archivo) and [Space Mono](https://github.com/googlefonts/spacemono), both under the SIL Open Font License |
| `grain.png`, icons, `og.png` | Film grain texture, favicons and the link preview image |

## Contributing

Issues and pull requests are welcome, especially new film stocks, cameras and formats.

## Licence

The code is released under the [MIT License](LICENSE). The bundled libraries and fonts keep their own licences, which are included next to them in `vendor/` and `fonts/`.

Vibe coded by [Shoekery](https://www.instagram.com/shoekery/).
