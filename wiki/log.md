# Source Ingestion Log

Append-only record of source documents and raw materials added to or ingested into the wiki.

Do not use this as a general agent activity log. Structural edits, formatting changes, and routine page maintenance do not need entries unless they correspond to adding or ingesting a source document.

## 2026-05-24

- Added initial source registry entries in `wiki/references/sources.md` for ČEZ Distribuce, EG.D, PREdistribuce, ČEPS, ERÚ, and Czech legal-reference pages used to seed the first hardware-focused wiki pages.
- Added initial Wikimedia Commons image-source entries in `wiki/references/images.md` and curated three local hardware photos under `wiki/assets/photos/`.
- Added first source-backed claim note: `wiki/claims/cesta-elektriny.md`.
- Added raw source bundle `raw/manifests/2026-05-24-initial-source-bundle.md` with ČEZ Distribuce, EG.D, PREdistribuce, and ERÚ captures for future claim extraction.
- Added raw HTML captures under `raw/web/distributors/` and `raw/web/regulators/`, plus EG.D connection PDF under `raw/documents/distributors/`.
- Recorded failed EG.D transformer-station PDF URL in the raw manifest only; the downloaded not-found page was deleted and must not be stored as raw source material.
- Added raw provenance backfill bundle `raw/manifests/2026-05-24-wiki-provenance-backfill.md` for sources already cited by the initial Czech wiki pages and registries, including ČEZ safety pages, ČEPS Vyjadřovací portál, Wikimedia file/category pages, legal-reference pages, and raw copies of the three curated Wikimedia photos.
- Rechecked the cited EG.D transformer-station PDF URL; it again returned HTML instead of a PDF, so the wrong-content download was deleted and recorded only as a rejected download in the provenance backfill manifest.
- Added legacy Czech wiki snapshots under `raw/field-notes/legacy-wiki-cs/` and manifest `raw/manifests/2026-05-24-legacy-wiki-cs-snapshots.md` to preserve pre-regeneration page content as raw reconstruction material.

