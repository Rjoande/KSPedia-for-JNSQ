KSPedia for JNSQ+GEP
====================

KSPedia for JNSQ+GEP provides in-game reference pages tailored to the JNSQ planet pack together with GEP (Grannus Expansion Pack).
It includes:
- A complete Delta-V Map for the rescaled JNSQ system, plus the Grannus Delta-V Map
- Antenna Distances based on OhioBob’s data, including Grannus, adapted for KSPedia
- A Planet Wiki inspired by the original work of jandcando, with all the GEP bodies

These pages appear directly inside the KSPedia, offering quick access during flight and mission planning.

Installation
------------
1. Remove any previous JNSQ_KSPedia.ksp or JNSQ-GEP_KSPedia.ksp file and any existing JNSQ_KSPedia folder from your GameData directory.
2. Drop the new JNSQ_KSPedia folder into your GameData directory.
3. Launch the game. The new KSPedia pages will appear automatically.

Install only one package: this one is for JNSQ+GEP; if you play JNSQ without GEP, use KSPedia for JNSQ instead. Using both at the same time is not supported.

Tested on KSP 1.12.x with JNSQ 0.10+ and GEP.

All figures are for JNSQ's 2.7x scale of the stock system; GEP figures
assume GEP's own JNSQ rescale (GEP_Rescale, GEP bodies 2.5x).

Source code, both packages and full documentation:
https://github.com/Rjoande/KSPedia-for-JNSQ

Sending logs and screenshots
----------------------------
If a bug is hard to describe, files help more than words. Zip them and
upload the archive here (no account needed):
https://www.dropbox.com/request/3yix5g4b6kxagxwebn10

Name the zip JNSQ-GEP-KSPedia_<issue number or forum nick>.zip (for example
JNSQ-GEP-KSPedia_issue12.zip) and mention it in your issue or forum post.

Useful files, in order of importance:
- KSP.log, in the KSP folder
- Player.log:
  Windows: %USERPROFILE%\AppData\LocalLow\Squad\Kerbal Space Program\Player.log
  Linux:   ~/.config/unity3d/Squad/Kerbal Space Program/Player.log
  macOS:   ~/Library/Logs/Unity/Player.log
- the list of files in GameData/JNSQ_KSPedia/ (a screenshot of the folder is fine)
- screenshots of the KSPedia page (F1, saved in Screenshots/)

Please reproduce the problem in a fresh game session first, then quit KSP
before zipping, so the logs are complete.

Privacy: logs contain the paths of your KSP install, which on Windows
usually include your user name. Edit them out if you prefer; it does not
affect the diagnosis. Dropbox asks for a name and an email before
uploading: a nickname is fine. Files are deleted once the issue is closed.

License
-------
KSPedia for JNSQ is released under the Creative Commons
Attribution-NonCommercial-NoDerivatives 4.0 International license
(CC BY-NC-ND 4.0, full text in LICENSE.txt): share it with credit,
for non-commercial purposes only, and do not distribute modified versions.

Some page content is derived from third-party material, which remains under
its authors' licenses:
- Delta-V maps: JNSQ (concept and calculations by OhioBob, artwork by
  JadeOfMaar), CC BY-NC-ND 3.0; Grannus map from GEP (by OhioBob), adapted
  for the JNSQ rescale, CC BY-NC-ND 4.0
- Antenna Ranges chart: adapted from OhioBob's chart in JNSQ, CC BY-NC-ND 3.0
- Planet images and body data: JNSQ (CC BY-NC-ND 3.0) and GEP (CC BY-NC-ND 4.0)

OhioBob was reached upon the first release and had no objection to the
adapted charts and maps.

Credits to:
- jandcando (original Planetary Wiki)
- OhioBob (original antenna distances, Delta-V map concept, GEP)
- JadeOfMaar (Delta-V map artwork)
- Team Galileo for JNSQ and GEP
