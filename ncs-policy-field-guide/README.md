# NCS Policy Field Guide

An interactive guide to current US policies that touch natural climate solutions (NCS) in forests, farms and soils, grasslands, wetlands, coasts and urban trees. It covers 299 policies, each tagged by its connection to the USDA Forest Service. Status is as of December 8, 2026.

## Open it
- **Hosted:** with GitHub Pages on for this repo (Settings → Pages → deploy from `main`, root), the guide is at `/ncs-policy-field-guide/`.
- **Locally:** `index.html` loads `inventory.json` from the same folder, so serve the folder rather than double-clicking the file. For example, run `python3 -m http.server` here and open http://localhost:8000.

## What's here
| Path | What it is |
|---|---|
| `index.html` | The guide: landscape map, explore and search, 2025–26 timeline, 2027 watch list, flashcards and quiz. A switch filters everything to the Forest Service stratum or to non-FS policy |
| `inventory.json` | The data the page reads, one record per policy |
| `inventory/` | The full archive: README (scope, Forest Service strata, key takeaways), a one-page brief per policy, the index, the 2027 watch list, sources, gaps and verification notes, and CSV, XLSX and JSON files |

It's a desk inventory, not legal advice. Each record shows how confident we are that its status is current; see `inventory/GAPS-AND-VERIFICATION.md`.
