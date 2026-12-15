# Ready4H2 Gas Package Map

Interactive map of national approaches to implementing the EU Hydrogen and Decarbonised Gas Market Package (Directive (EU) 2024/1788 and Regulation (EU) 2024/1789).

**Live site:** https://ready4h2.github.io/ready4h2-gas-package-map/

- Distribution-level data and case studies for the 27 EU Member States, from official sources only (parliaments, official gazettes, ministries, regulators, EU institutions, industry associations)
- ACER Opinion No 17/2026 on gas and hydrogen national network development plans (transmission level, EU-27)
- Norway (EEA EFTA state) and United Kingdom (non-EU) as comparators, with official sources in each country profile
- Eight languages; Explore, Compare and Briefing views; works on desktop and mobile

The application is a single self-contained `index.html` with no build step or backend. To update it, replace `index.html` and push to `main`; GitHub Pages republishes automatically.

Useful links: `#compare` and `#brief` open those views, `#tso` (or `#acer`) opens the transmission level, `#dso` the distribution level.

## Versions
- `index.html` — V7.7: one clear "Last updated" date shown under the title (in all 8 languages); the separate dates in the source lines and footer removed. Data unchanged from V7.6.
- `archive/v7.6/index.html` — V7.6: V7.5 data plus the review fixes (map clicks and previous/next work when embedded; source list no longer closes when the host page resizes the iframe; drop-down country list; Switzerland coloured as non-EU in every view; no permanent labels for Norway and the UK); case studies re-based on official sources only; Ready4H2 overview report removed as a source; unofficial sources replaced for BE, CY, CZ, FR, GR, HR, MT, PT, RO.
- `archive/v7.5/index.html` — V7.5: distribution-level data checked again on 14 December 2026. Denmark: transposition act adopted by the Folketing on 3 December 2026 (now partly adopted). Germany: bill adopted by the Bundestag on 10 December 2026. Spain: Royal Decree 1062/2026 (gas bill information). Poland: project UC174 in the government work programme. Lithuania: Hydrogen Law presented to the Seimas. EUR-Lex counts updated for AT, BE, CZ, EE, ES, LV, PL, RO.
- `archive/v7.4/index.html` — V7.4 (data checked 19 October 2026).
- `archive/v7.3/index.html` — V7.3: same content as V7.2, moved to the Ready4H2 GitHub account (new address ready4h2.github.io).
- `archive/v7.2/index.html` — V7.2: one set of themes with a transmission (TSO) / distribution (DSO) switch; distribution-level transposition data for all 27 Member States from official national sources (checked 19 October 2026).
- `archive/v7.1/index.html` — V7.1 (UX/UI redesign on V7 data).
- `archive/v7/index.html` — previous V7, kept for recovery (also recoverable from git commit `5950949`).

## Embedding (e.g. on ready4h2.com)
- Add `?embed=1` to the page URL inside an iframe: the page hides its own brand bar, uses the light theme (`&theme=auto` keeps the visitor's light/dark setting), removes sticky elements and reports its height to the parent window with `postMessage({type: "r4h2-map:height", height})`. On a view change it also sends `{type: "r4h2-map:scrollTop"}`.
- `embed-example.html` shows how to embed the live GitHub Pages version (updates appear automatically), with an optional click-to-load consent box, plus the few lines of parent-page script that resize the iframe.
- In embed mode the page writes nothing to browser storage and sets no cookies.
- Language can be preset with `&lang=de` (en, de, fr, es, it, nl, cs, sk).
- Fonts (IBM Plex Sans, Bricolage Grotesque; SIL Open Font License 1.1) are embedded in the file: the page makes no external requests.
