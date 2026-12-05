# KSPedia for JNSQ

*KSPedia for JNSQ* adds in-game reference pages for the JNSQ planet pack to the KSPedia, so you can plan your missions without leaving the game.

It includes:
- A complete **Delta-V Map** for the rescaled JNSQ system
- **Antenna Distances** based on OhioBob’s data, adapted for KSPedia
- A **Planet Wiki** inspired by the original work of jandcando, with a page for every body

Discussion and support: [forum thread](https://forum.kerbalspaceprogram.com/topic/229323-kspedia-112-kspedia-for-jnsqgep-delta-v-map-planetwiki/).

## Two packages: pick one

| Package | For | Contents |
|---|---|---|
| **KSPedia for JNSQ** | JNSQ alone | Delta-V Map, Antenna Range, Planet Wiki of the Kerbol system |
| **KSPedia for JNSQ+GEP** | JNSQ with GEP (Grannus Expansion Pack) | Everything above, plus the Grannus Delta-V Map, the Antenna Range chart including Grannus and the Planet Wiki pages of the GEP bodies |

Both packages install into the same `GameData/JNSQ_KSPedia` folder. **Install only one of them**: using both at the same time is not supported.

## Installation

1. Download the package you need from the [latest release](https://github.com/Rjoande/KSPedia-for-JNSQ/releases/latest).
2. Remove any previous `JNSQ_KSPedia.ksp` or `JNSQ-GEP_KSPedia.ksp` file and any existing `JNSQ_KSPedia` folder from your `GameData` directory.
3. Drop the new `JNSQ_KSPedia` folder into your `GameData` directory.
4. Launch the game: the pages appear in the KSPedia under **Delta-V Map** and **Planet Wiki**.

No plugins and no ModuleManager patches: each package is a single KSPedia asset bundle (`jnsq.ksp` or `gep.ksp`).

Tested on **KSP 1.12.x** with **JNSQ 0.10+** (and GEP for the JNSQ+GEP package).

## Repository layout

```
Release/JNSQ/GameData/JNSQ_KSPedia/   jnsq.ksp + README.txt   (the "KSPedia for JNSQ" package)
Release/GEP/GameData/JNSQ_KSPedia/    gep.ksp  + README.txt   (the "KSPedia for JNSQ+GEP" package)
UnityProject/                         Unity project that builds both bundles
```

## Building from source

The bundles are built with **Unity 2019.4.41f2** and Squad's PartTools for KSP 1.12.

1. Clone the repository with Git LFS enabled (`git lfs install` first): the page images in `Assets/slides` are stored with LFS.
2. Open `UnityProject` with Unity 2019.4.41f2.
3. Import the third-party packages, which are not included in this repository:
   - **PartTools for KSP 1.12** (`PartTools_PackageForModders.unitypackage`): provides `Assets/PartTools`, `Assets/Plugins/KSPAssets` and `Assets/SquadCore`;
   - **TextMesh Pro 1.0.56** (`TextMesh_Pro_-_Release_1.0.56.2017.3.0b2_dll_only.unitypackage`): provides `Assets/TextMesh Pro`.

   The packages keep their original GUIDs, so the pages stay linked to their components after the import.
4. Pages live in `Assets/_JNSQ` (bundle `jnsq`) and `Assets/_JNSQ-GEP` (bundle `gep`); most GEP pages are prefab variants of the JNSQ ones. Bundle and KSPedia definitions are in `Assets/XML`.
5. In the KSPAssets windows, update the `jnsq` and `gep` bundles and KSPedia databases, then build both bundles.
6. Copy `AssetBundles/jnsq.ksp` and `AssetBundles/gep.ksp` into the matching `Release/<JNSQ|GEP>/GameData/JNSQ_KSPedia` folder.

## License

[CC0 1.0 Universal](LICENSE)

Credits to:
- jandcando (original Planet Wiki)
- OhioBob (original antenna distances)
- Team Galileo for JNSQ and GEP
