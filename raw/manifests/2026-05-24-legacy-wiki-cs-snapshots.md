# Legacy Czech wiki snapshots

- Captured: 2026-05-24
- Purpose: preserve the current Czech wiki page contents in `raw/` before future deletion/regeneration of `wiki/cs/` pages.
- Status: legacy extracted notes, not independent external sources.

## Snapshot rules

These snapshots preserve information that was already assembled in `wiki/cs/` before the raw/wiki workflow was fully separated. Use them as reconstruction and comparison material only. When regenerating publishable wiki pages, prefer external raw sources and claim notes; keep unsupported legacy statements as `TODO: overit`.

## Snapshots

| Original wiki file | Raw snapshot | Original SHA-256 |
| --- | --- | --- |
| `wiki/cs/cesta-elektriny.md` | `raw/field-notes/legacy-wiki-cs/cesta-elektriny.md` | `e4072b194697afdae5d2af5d4aa0838a338d31ae79fc5bdc2a2ba53619c8dd2d` |
| `wiki/cs/index.md` | `raw/field-notes/legacy-wiki-cs/index.md` | `91202d8a5de6cca6d6d120a8a3007df565d6a93091f291cfb6ef02adda7826c0` |
| `wiki/cs/jisteni-a-ochrany.md` | `raw/field-notes/legacy-wiki-cs/jisteni-a-ochrany.md` | `4baec94f36354c1769b1524822b4c08dda31763855edc40ee17ff3061cc1502c` |
| `wiki/cs/mereni-a-pripojky.md` | `raw/field-notes/legacy-wiki-cs/mereni-a-pripojky.md` | `8fae8c541430e3fbed2e8e1e05d93148d124c689aeb0bc4f44bf03236bd3f1eb` |
| `wiki/cs/transformovny.md` | `raw/field-notes/legacy-wiki-cs/transformovny.md` | `bb773b5a7259168f3b4541886260b349a116a1479895591c8b28c13fce6b32f3` |
| `wiki/cs/uzemneni-a-bezpecnost.md` | `raw/field-notes/legacy-wiki-cs/uzemneni-a-bezpecnost.md` | `e20f8c6df435ed107ed33604fdd6c8e4e3e838e37efed216cfaf67d2741b0846` |
| `wiki/cs/vedeni-a-kabely.md` | `raw/field-notes/legacy-wiki-cs/vedeni-a-kabely.md` | `0bb187f60ebec2962601e5c81f1902e348ee4b61522907071cad49939d87a616` |

## Known limitations

- These files include page-level prose that may combine sourced claims, agent interpretation, and `TODO: overit` placeholders.
- Image paths inside the snapshots are preserved as they appeared in `wiki/cs/`; they are not expected to resolve from this raw folder.
- The cited EG.D transformer-station PDF has no valid raw capture as of this manifest. See `raw/manifests/2026-05-24-wiki-provenance-backfill.md`.
