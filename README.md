# State of Website Tracking 2027: data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24911192.svg)](https://doi.org/10.5281/zenodo.24911192)

The aggregated data behind [State of Website Tracking 2027](https://noxtag.com/state-of-website-tracking/), noxtag's study of GA4, Google Tag Manager, Consent Mode, consent tools and server-side tagging on 1,000 of the web's most-visited sites.

## Key findings

- GA4 runs on 59% of the top sites.
- 72% of GA4 sites send data with no Consent Mode configured.
- 18% of GA4 sites still load Universal Analytics code.
- 23% of GA4 sites send data to two or more GA4 properties. This is the double-counting rate.
- Server-side tagging has reached about 1 in 10 GA4 sites.

## Method

- **Source:** the HTTP Archive 1 November 2026 desktop crawl (home pages).
- **Sample:** 1,000 sites drawn at random from the 5,958 home pages ranked in the Chrome UX Report top 10,000. That's 108 sites from the top 1k, 383 from 1k–5k and 509 from 5k–10k.
- **Detection:** we read every Google Analytics, GTM and consent request.

The detection rules, SQL and limitations are in the [study's methodology](https://noxtag.com/state-of-website-tracking/#methodology).

## File

`noxtag-state-of-website-tracking-2027.csv` has one row per metric. Each metric has a numerator (`_n`) and a denominator (`_d`), both for all sites and for each rank bucket.

## Cite

> noxtag (2026). State of Website Tracking 2027: GA4, Google Tag Manager and consent on 1,000 top websites. Data: HTTP Archive, November 2026 crawl. https://noxtag.com/state-of-website-tracking/ Dataset DOI: https://doi.org/10.5281/zenodo.24911192

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse is free with attribution and a link to the study.
