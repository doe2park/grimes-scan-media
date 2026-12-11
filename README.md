# Grimes scan media

Published Gaussian models and 360° panoramas of the Grimes building, served as a static GitHub Pages site for the main
viewer at https://doe2park.github.io/Graduate-Project/ (`scan-compare.html`, `scan-splat.html`, `scan-photo.html`,
`scan-xr.html`).

- Source: the `scan-assets/gaussian/` and `scan-assets/panoramas/` folders of the main research repository, moved here on
  10 Dec 2026 (main repository commit `73ad48b2d`) because the main Pages site passed GitHub Pages' 1 GB limit.
- Files are copied byte for byte: no recompression, re-encoding or renaming.
- Path mapping: `scan-assets/gaussian/<path>` = `https://doe2park.github.io/grimes-scan-media/gaussian/<path>` and
  `scan-assets/panoramas/<path>` = `https://doe2park.github.io/grimes-scan-media/panoramas/<path>`. The other scan files
  are on the sibling site https://doe2park.github.io/grimes-scans/.

Contents

- `panoramas/`: 360° panoramas of the 6 May 2026 capture with `manifest.json`, mobile derivatives in `panoramas/mobile/`
  and the source checksums in `source-provenance.json`.
- `gaussian/2026-05-06/`: Gaussian model trained from the 6 May 2026 capture (`viewer.json` lists the files and the camera).
- `gaussian/2026-10-18/zones/`: published zones of the 18 Oct 2026 capture (`index.json` lists them).

Gaussian models are trained appearance, experimental, not surveyed geometry; placements on the BIM are provisional.
Rights and use: https://doe2park.github.io/Graduate-Project/rights.html

Do not edit these files by hand; changes come from the main repository's publishing scripts.
