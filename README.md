![KSPedia for JNSQ/GEP](https://rjoande.github.io/headers/kspedia-jnsq.jpg)

[![Version](https://img.shields.io/github/v/release/Rjoande/KSPedia-for-JNSQ?include_prereleases&label=version&labelColor=1b2130&color=f2a541)](https://github.com/Rjoande/KSPedia-for-JNSQ/releases)

# KSPedia for JNSQ

*KSPedia for JNSQ* adds in-game reference pages for the JNSQ planet pack to the KSPedia, so you can plan your missions without leaving the game: Delta-V figures, antenna ranges and a wiki page for every body are one click away, in the VAB, at the space center or in flight.

<p align="center">
  <img src="docs/images/planet-wiki.jpg" alt="Planet Wiki for JNSQ, home page" width="720">
</p>

Discussion and support: [forum thread](https://forum.kerbalspaceprogram.com/topic/229323-kspedia-112-kspedia-for-jnsqgep-delta-v-map-planetwiki/).

## What's inside

| Delta-V Map | Antenna Ranges | Planet Wiki |
|:---:|:---:|:---:|
| [![Delta-V Map](docs/images/delta-v-map.jpg)](docs/images/delta-v-map.jpg) | [![Antenna Ranges](docs/images/antenna-ranges.jpg)](docs/images/antenna-ranges.jpg) | [![Planet Wiki page of Kerbin](docs/images/wiki-kerbin.jpg)](docs/images/wiki-kerbin.jpg) |
| The official JNSQ protractor-style map: ejection, plane change and orbit insertion for every planet, ascent and descent for every moon. | When each antenna reaches each body, for every DSN level, on a log scale of the distance from Kerbin. Based on OhioBob’s chart. | One page per body, inspired by jandcando’s Planetary Wiki. |

Each **Planet Wiki** page gathers what you need before a mission:

- **Science:** the multiplier of every situation (Landed, Flying Low/High, Space Low/High), so you know where an experiment pays most;
- **Situation boundaries:** the altitudes that separate Flying Low from Flying High and Space Low from Space High, the top of the atmosphere and the sphere of influence;
- **Orbit and transfer:** orbital period and inclination, synchronous orbit altitude, Δv to escape or to get there, transfer phase angle;
- **Surface:** gravity, Δv to take off, sidereal day, solar panel efficiency, number of biomes, lowest and highest points.

A **Notes** page in the Planet Wiki explains how "Low Orbit", "Getting There" and "Escape Δv" are defined and how the planet distances were computed.

No more guessing atmospheric limits or digging through configs: Duna’s upper edge, Kerbin’s thresholds and many other details are available directly in the game.

> **Scale.** All figures are for JNSQ’s **2.7x** scale of the stock system. The GEP figures assume GEP’s own JNSQ rescale (the `GEP_Rescale` configs shipped with GEP, which enlarge the GEP bodies **2.5x**).

## Two packages: pick one

| Package | For | Contents |
|---|---|---|
| **KSPedia for JNSQ** | JNSQ alone | Delta-V Map, Antenna Ranges, Planet Wiki of the Kerbol system (Kerbol, 11 planets and their moons) |
| **KSPedia for JNSQ+GEP** | JNSQ with GEP (Grannus Expansion Pack) | Everything above, plus the Grannus Delta-V Map, the Antenna Ranges chart extended to Grannus and the Planet Wiki pages of the GEP bodies |

Both packages install into the same `GameData/JNSQ_KSPedia` folder. **Install only one of them**: using both at the same time is not supported. On CKAN the two packages conflict with each other, so CKAN installs only one.

### The GEP package

| Grannus Delta-V Map | Antenna Ranges with Grannus |
|:---:|:---:|
| [![Grannus Delta-V Map](docs/images/delta-v-map-grannus.jpg)](docs/images/delta-v-map-grannus.jpg) | [![Antenna Ranges with Grannus](docs/images/antenna-ranges-gep.jpg)](docs/images/antenna-ranges-gep.jpg) |

The Planet Wiki adds Grannus, Taranis, Toutatis, Nodens (with Belisama), Sucellus (with Caireen), Sirona (with Airmed, Borvo and Damona), Epona (with Rosmerta and RAB-58E) and Cernunnos.

## Installation

1. Download the package you need from the [latest release](https://github.com/Rjoande/KSPedia-for-JNSQ/releases/latest).
2. Remove any previous `JNSQ_KSPedia.ksp` or `JNSQ-GEP_KSPedia.ksp` file and any existing `JNSQ_KSPedia` folder from your `GameData` directory.
3. Drop the new `JNSQ_KSPedia` folder into your `GameData` directory.
4. Launch the game and open the KSPedia: the pages are under **Delta-V Map** and **Planet Wiki**.

No plugins and no ModuleManager patches: each package is a single KSPedia asset bundle (`jnsq.ksp` or `gep.ksp`).

Tested on **KSP 1.12.x** with **JNSQ 0.10+** (and GEP for the JNSQ+GEP package).

## Repository layout

```
Release/JNSQ/GameData/JNSQ_KSPedia/   jnsq.ksp, .version, README.txt, LICENSE.txt   (the "KSPedia for JNSQ" package)
Release/GEP/GameData/JNSQ_KSPedia/    gep.ksp,  .version, README.txt, LICENSE.txt   (the "KSPedia for JNSQ+GEP" package)
UnityProject/                         Unity project that builds both bundles
docs/images/                          images of this README
sources/                              data tables and vector sources of the pages
*.netkan                              CKAN metadata of the two packages
CHANGELOG.md                          changes of each version
ROADMAP.md                            planned changes
```

## Building from source

The bundles are built with **Unity 2019.4.41f2** and Squad's PartTools for KSP 1.12.

1. Clone the repository with Git LFS enabled (`git lfs install` first): the page images in `UnityProject/Assets/slides` and the bundles are stored with LFS.
2. Open `UnityProject` with Unity 2019.4.41f2.
3. Import the third-party packages, which are not included in this repository:
   - **PartTools for KSP 1.12** (`PartTools_PackageForModders.unitypackage`): provides `Assets/PartTools`, `Assets/Plugins/KSPAssets` and `Assets/SquadCore`;
   - **TextMesh Pro 1.0.56** (`TextMesh_Pro_-_Release_1.0.56.2017.3.0b2_dll_only.unitypackage`): provides `Assets/TextMesh Pro`.

   The packages keep their original GUIDs, so the pages stay linked to their components after the import.
4. Pages live in `Assets/_JNSQ` (bundle `jnsq`) and `Assets/_JNSQ-GEP` (bundle `gep`); most GEP pages are prefab variants of the JNSQ ones. Bundle and KSPedia definitions are in `Assets/XML`.
5. In the KSPAssets windows, update the `jnsq` and `gep` bundles and KSPedia databases, then build both bundles.
6. Copy `AssetBundles/jnsq.ksp` and `AssetBundles/gep.ksp` into the matching `Release/<JNSQ|GEP>/GameData/JNSQ_KSPedia` folder.

## Sending logs and screenshots

If a bug is hard to describe, files help more than words. Zip them and upload
the archive here — no account needed:

**https://www.dropbox.com/request/3yix5g4b6kxagxwebn10**

Name the zip `<package>_<issue number or forum nick>.zip`, where `<package>` is
`JNSQ-KSPedia` or `JNSQ-GEP-KSPedia` (for example `JNSQ-KSPedia_issue12.zip`),
and mention it in your issue or forum post.

Useful files, in order of importance:

- `KSP.log`, in the KSP folder;
- `Player.log`:
  - Windows: `%USERPROFILE%\AppData\LocalLow\Squad\Kerbal Space Program\Player.log`
  - Linux: `~/.config/unity3d/Squad/Kerbal Space Program/Player.log`
  - macOS: `~/Library/Logs/Unity/Player.log`
- the list of files in `GameData/JNSQ_KSPedia/` (a screenshot of the folder is fine);
- screenshots of the KSPedia page (F1, saved in `Screenshots/`).

Please reproduce the problem in a fresh game session first, then quit KSP
before zipping, so the logs are complete.

**Privacy.** Logs contain the paths of your KSP install, which on Windows
usually include your user name. Edit them out if you prefer; it does not
affect the diagnosis. Dropbox asks for a name and an email before uploading:
a nickname is fine. Files are deleted once the issue is closed.

## License

KSPedia for JNSQ is released under the [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International](LICENSE) license (CC BY-NC-ND 4.0), the same family of licenses as the planet packs it documents. You may share the packages and the contents of this repository, with credit, for non-commercial purposes only; you may not distribute modified versions.

Some page content is derived from third-party material, which remains under its authors' licenses:

| Material | Source | License |
|---|---|---|
| JNSQ Delta-V map | JNSQ (concept and calculations by OhioBob, artwork by JadeOfMaar) | [CC BY-NC-ND 3.0](https://creativecommons.org/licenses/by-nc-nd/3.0/) |
| Antenna Ranges charts | Adapted from OhioBob’s chart included in JNSQ | [CC BY-NC-ND 3.0](https://creativecommons.org/licenses/by-nc-nd/3.0/) |
| Grannus Delta-V map | GEP (by OhioBob), adapted for the JNSQ rescale | [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) |
| Planet images and body data | JNSQ and GEP | CC BY-NC-ND 3.0 (JNSQ), CC BY-NC-ND 4.0 (GEP) |

OhioBob was reached upon the first release and had no objection to the adapted charts and maps.

Versions up to 1.1.1 were released under CC0 1.0; later versions are released under CC BY-NC-ND 4.0.

Credits to:
- jandcando (original Planetary Wiki, which inspired the Planet Wiki)
- OhioBob (original antenna distances, Delta-V map concept and calculations, GEP)
- JadeOfMaar (Delta-V map artwork)
- Team Galileo for JNSQ and GEP
