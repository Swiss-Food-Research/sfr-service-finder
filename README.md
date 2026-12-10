# SFR service finder

The services of Swiss Food Research, in German, French and English. Visitors pick the question they face and see the services that fit, with all services listed below.

- Live: https://swiss-food-research.github.io/sfr-service-finder/ (add `?lang=fr` or `?lang=en`)
- Preview with language and phone-width switches: https://swiss-food-research.github.io/sfr-service-finder/preview.html
- Built on the SFR Design System 2026: Funnel Sans, the design-system icons and the pillar colours.
- Every text comes from the SFR Service Catalogue 2027.

## Where things are

| What | File |
| --- | --- |
| Texts in German, French, English | `content/de.json`, `content/fr.json`, `content/en.json` |
| Which services exist, their pillar, icon, member advantage, pilot flag, links and next step; the six questions and the services each shows; the overview columns | `content/structure.json` |
| Links (membership, coaching, forms) per language | `links` in each language file |
| Page, layout and behaviour | `index.html`, `assets/style.css`, `assets/app.js` |
| Icons and fonts | `assets/icons/`, `assets/fonts/` |
| Which catalogue version was last carried over | `content/catalogue-sync.json` |

## For search engines and AI tools

The interactive page builds itself in the browser and is set to noindex. Each publish therefore also builds, from the same content files:

| File | Use |
| --- | --- |
| https://swiss-food-research.github.io/sfr-service-finder/static/de.html (also `fr.html`, `en.html`) | Every service as plain HTML text plus schema.org JSON-LD |
| https://swiss-food-research.github.io/sfr-service-finder/services.jsonld | The schema.org data for all three languages |
| https://swiss-food-research.github.io/sfr-service-finder/llms.txt | Plain-text summary of SFR and its services for AI tools |

The builder is `tools/build_static.py`. A check runs before every publish: the three language files must match, every service, question, link and icon must exist, and the page is clicked through in a headless browser in all three languages on desktop and mobile. If the check fails, nothing is published.

## Internal documentation

How to change and publish texts, decisions and open points live in the private repository `Swiss-Food-Research/sfr-hub-internal` (`docs/service-finder.md`), for SFR staff.
