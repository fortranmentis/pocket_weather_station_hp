# Pocket Weather Station · Website

The bilingual product website for **Pocket Weather Station / 주머니 기상대**, published with GitHub Pages.

- [English](https://fortranmentis.github.io/pocket_weather_station_hp/)
- [한국어](https://fortranmentis.github.io/pocket_weather_station_hp/ko/)
- Privacy policy: [English](https://fortranmentis.github.io/pocket_weather_station_hp/privacy/) · [한국어](https://fortranmentis.github.io/pocket_weather_station_hp/ko/privacy/)
- Support: [English](https://fortranmentis.github.io/pocket_weather_station_hp/support/) · [한국어](https://fortranmentis.github.io/pocket_weather_station_hp/ko/support/)

An Apple-inspired presentation with large typography, open space, a muted LCD-green palette, and actual app screenshots. Includes the three-view app tour, LCD display, pressure-flow map, widgets and device integration, forecast explanation, a guide to the prediction models, a grid of smaller features, a filtered 14-screen gallery with keyboard-accessible magnification, data handling, and FAQs, plus a page that explains each prediction model, and privacy policy and support pages for the App Store listing. This is an independent project, without Apple affiliation.

## Develop

No npm dependencies or runtime framework. The generated HTML is committed, so GitHub Pages can serve the repository root directly.

```sh
python3 scripts/build.py
python3 scripts/check.py
node --check assets/app.js
python3 -m http.server 4173 --bind 127.0.0.1
```

Open `http://localhost:4173/` or `http://localhost:4173/ko/`.

Edit `scripts/content.json` for both languages, then regenerate with `scripts/build.py`; it writes the home, models, privacy, and support pages and `sitemap.xml`. Shared presentation and interactions live in `assets/style.css` and `assets/app.js`. All local links work beneath the GitHub Pages project path. Change `BASE` in the generator and `robots.txt` if the domain or repository path changes. Crawlers read only the domain-root `robots.txt`, so submit `sitemap.xml` in Search Console or list it in the user site's `robots.txt`.

## Publication

GitHub Pages source: **main branch → / (root)**. `.nojekyll` preserves the plain static site. Push the reviewed HTML, assets, and sources to `main` to update the site. The website repository is separate from the native app repository, which is private; `check.py` fails if a page links to it.

## Content and imagery

Copy was checked against the app README, changelog, and source at app revision `e8ae7d499bdf9f100aed4a905abcf8f852e35bfc` (2026-12-15). Source project version: `0.1.0`. The site announces an upcoming App Store launch, as requested by the project owner, without a release date or a live download link. It does not imply current store availability or measured forecast improvements.

The 14 English screenshots were captured on 2026-12-15 from app revision `e8ae7d4` in the iOS Simulator (iPhone 18 Pro, 1206×2622, en_US locale with metric units, location Seattle), using the app's simulator-only fixtures (simulated storm history, approaching front, engine scores, iPad reference station, Watch pressure); the radar, map, forecasts and nearby stations are live data from that moment. Each has a full-resolution JPEG and a 600-pixel-wide variant. `assets/social-preview.jpg` (1200×630) combines the Home and Chart screens. Korean page copy is localized, while the screenshots remain in English. The app icon comes from the current app asset catalog. Website images are copies; native app assets were not modified.

The prediction models section was checked on 2026-12-23 against the app source at revision `474bfbc`: 15 blends (r2.1–r3.5, default r2.1) and the trial models, 8 MOS (r4.0–r4.7) and 6 on-device (r5.0–r5.5). Update the counts in `modelsTitle`, `modelFamilies`, `compareBody`, and `modelsPage` when the app adds or removes a model, and the 29 in `scripts/check.py`. The figures in `modelsPage` (tree and input counts, r5.0 weights, the r4.0 worked example, training dates and case counts) were read or calculated from the bundled `MOSShadow.json` and `MOSDevice.bin`; recheck them when either file changes.

Forecast weights are default blend inputs, not accuracy measurements. Flow/arrival estimates are heuristic. Temperature and humidity are provider values. Optional iCloud sharing is on by default and can transmit rounded location and pressure summaries; detailed local records are not a claim that no data leaves the device. Refer to current app documentation for implementation details and service requirements.
