# Sources

Working files behind the KSPedia pages. They are not needed to build the bundles (the finished page images are in `UnityProject/Assets/slides`), but they are the starting point for updating the pages.

| Folder | Contents |
|---|---|
| `data/` | Body data, see below |
| `planet-wiki/` | Blank Planet Wiki page templates (`PlanetWiki-templates.psd`), one artboard per layout: `planet`, `planet_barren`, `moon`, `moonAtm` |
| `antenna-ranges/` | Full-resolution Antenna Ranges chart for JNSQ (`JNSQAntennaRange.png`), adapted from OhioBob’s original |

The Antenna Ranges chart for JNSQ+GEP is `UnityProject/Assets/slides/JNSQ-GEPAntennaRange.png`.

The vector sources of the JNSQ Delta-V map (protractor-style map by OhioBob, artwork by JadeOfMaar) are not included here: they ship with the [JNSQ release](https://github.com/Galileo88/JNSQ).

## `data/`

| File | Contents |
|---|---|
| `bodies.csv` | Orbits of every JNSQ and GEP body (GEP at 2.5x), with the gravitational parameter of the parent body. This is the only orbit table. `meanAnomalyAtEpoch` is in radians |
| `JNSQ_KSPedia.xlsx` | JNSQ page data. Sheets: `database` (one row per body: radius, μ, rotation, SOI, distances from Kerbin, low orbit, Δv to escape, colors, transfer phase angle), `elevation` (lowest and highest points with coordinates), `calc` (helper to format periods, solar panel efficiency and phase angles) |
| `GEP_KSPedia.xlsx` | GEP page data at 2.5x. Sheets: `database` (periods, distances, Δv, science multipliers, elevation, transfers), `CommNet2_5x` (DSN ranges), `elevation` |
| `jnsq-database.csv`, `gep-database.csv` | Value exports of the two `database` sheets, so that changes show up in diffs. Re-export them when the spreadsheets change |

Units follow KSP: metres, seconds, m³/s² for μ, degrees for angles. In the JNSQ `database` sheet radii, semi-major axes and distances are in km; one Kerbin year is 15,768,000 s (365 days of 12 hours).
