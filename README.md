# EncroachmentMap

**An open 3D atlas of public land, lakes and parks reclaimed from encroachment. MIT License.**

EncroachmentMap places every official reclamation and demolition action on a 3D globe. Each site links to the agency release or news report it comes from. Layers so far: **HYDRAA** (Hyderabad), **DDA** (Delhi, incl. Yamuna floodplain), **Bengaluru** (GBA/BBMP, Bengaluru Urban district), **Gujarat** district administrations, **Uttar Pradesh** Anti-Land Mafia Task Force, and **Greater Chennai Corporation**. Each layer shows the agency's own reported total beside what is mapped.

## What is on the map
- One column per site, sized by acres reclaimed and coloured by land type (lake, government land, park).
- Date, district, survey number, action taken, reported value and a link to the source.
- A ⚖ flag where a court order or pending case is reported.
- Filters by land type, year and search, plus a running total measured against the agency's own reported figure.
- **Report a site**: public reports open as GitHub issues tagged `report-unverified`. Reports name locations only, never individuals or companies, and stay unverified until matched to an official source.

## Data
`data/sites.js` holds the dataset. Positions are at locality level (village or locality centre), not the exact parcel boundary.

## Roadmap
- Complete the HYDRAA layer to the agency-reported 3,325 acres (July 2026).
- Parcel-level boundaries from survey numbers.
- More Indian agencies, then agencies worldwide.

## Licence
MIT License © 2026 Dr. Jaideep Rao M.
