# Wiki provenance backfill

- Collected: 2026-05-24
- Purpose: backfill raw files for sources already cited by the first Czech wiki pages and source registries.
- Status: provenance capture; detailed claim extraction still belongs in `wiki/claims/`.

## Why this bundle exists

Some early `wiki/cs/` pages were drafted before the boundary between generated wiki pages and immutable `raw/` sources was fully established. This bundle captures the remaining cited source pages and media metadata so future regeneration can start from `raw/` rather than treating existing wiki prose as source material.

## Downloaded official and registry sources

| Raw file | Publisher | Original URL | Source type | Current wiki use | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| `raw/web/distributors/cezdistribuce-2026-proc-mi-nejde-elektrina.html` | ČEZ Distribuce | https://www.cezdistribuce.cz/cs/pro-zakazniky/potrebuji-vyresit/stavajici-pripojeni/proc-mi-nejde-elektrina | HTML capture | Cited by `wiki/cs/uzemneni-a-bezpecnost.md` for outage and breaker-check guidance. | `4fa1b2b65eae37bd5637b178c6d1e36916f65ea96545af8ac29bbb8ba2244b42` |
| `raw/web/distributors/cezdistribuce-2026-bezpecne-provadeni-orezu-stromovi.html` | ČEZ Distribuce | https://www.cezdistribuce.cz/cs/pro-zakazniky/potrebuji-vyresit/stavajici-pripojeni/bezpecne-provadeni-orezu-stromovi | HTML capture | Cited by `wiki/cs/uzemneni-a-bezpecnost.md` for work near overhead lines. | `642ff43921c798d54ee508cdeaf81338763b7fb8961a3af99a462d243e41fbbf` |
| `raw/web/transmission/ceps-2026-vyjadrovaci-portal.html` | ČEPS | https://vp.ceps.cz/ | HTML capture | Cited by `wiki/cs/uzemneni-a-bezpecnost.md` and `wiki/references/sources.md` for infrastructure-position and protective-zone context. | `7a02ed417dffe65e805123a6e1c894612c2d36ef24ab7a446574725de8240b8c` |
| `raw/web/legislation/zakonyprolidi-2026-zakon-458-2000.html` | Zákony pro lidi | https://www.zakonyprolidi.cz/cs/2000-458 | HTML capture | Listed in `wiki/references/sources.md` for later legal-context work. Verify against the official Sbírka zákonů before legal interpretation. | `3a160beab94d8201378649ba42da0db19a3ad7de37ffc696c213a4fb8cd9b938` |
| `raw/web/legislation/zakonyprolidi-2026-vyhlaska-16-2016.html` | Zákony pro lidi | https://www.zakonyprolidi.cz/cs/2016-16 | HTML capture | Listed in `wiki/references/sources.md` for later connection-rule context. Verify against the official Sbírka zákonů before legal interpretation. | `d6154fdbbe3ee71788ba42c3ac73891b596e82b46987050978f3ef405aece52e` |

## Downloaded Wikimedia source pages

| Raw file | Source | Original URL | Source type | Current wiki use | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| `raw/web/media/wikimedia-2026-file-czech-electricity-meter-and-fuse-box.html` | Wikimedia Commons | https://commons.wikimedia.org/wiki/File:Czech_electricity_meter_and_fuse_box.jpg | HTML capture | File metadata for the meter and fuse-box image used by `wiki/cs/cesta-elektriny.md` and `wiki/cs/mereni-a-pripojky.md`. | `dc366a7738a7d890252f2baa8880979e8651a23da40da69c87aa03a64a7cedd7` |
| `raw/web/media/wikimedia-2026-file-smichov-rozvodna-110-kv.html` | Wikimedia Commons | https://commons.wikimedia.org/wiki/File:Sm%C3%ADchov,_Kov%C3%A1k%C5%AF,_rozvodna_110_kV.jpg | HTML capture | File metadata for the 110 kV substation image used by `wiki/cs/cesta-elektriny.md` and `wiki/cs/transformovny.md`. | `bcf22ca5ac3fae5538c2893c40dda5f3be2828eb2bae33ff2f853988972acac3` |
| `raw/web/media/wikimedia-2026-file-krupa-stozarova-trafostanice.html` | Wikimedia Commons | https://commons.wikimedia.org/wiki/File:Krup%C3%A1,_rybn%C3%ADk_Na_N%C3%A1vsi,_trafostanice.jpg | HTML capture | File metadata for the pole-mounted transformer-station image used by `wiki/cs/cesta-elektriny.md` and `wiki/cs/transformovny.md`. | `2b68bf65e307d11e5a0b0be65615cced1d70b59926a30f1ab10a5bd8edc9d035` |
| `raw/web/media/wikimedia-2026-category-distribution-substations-czech-republic.html` | Wikimedia Commons | https://commons.wikimedia.org/wiki/Category:Distribution_substations_in_the_Czech_Republic | HTML capture | Cited by `wiki/cs/transformovny.md` and listed in `wiki/references/images.md`. | `ed94384fb0c6c7df085ce6f24c7cab650ecc33c92d43b525b8d024d95f6cde24` |
| `raw/web/media/wikimedia-2026-category-pole-mounted-transformers-czech-republic.html` | Wikimedia Commons | https://commons.wikimedia.org/wiki/Category:Pole-mounted_transformers_in_the_Czech_Republic | HTML capture | Cited by `wiki/cs/transformovny.md` and listed in `wiki/references/images.md`. | `3ffef3aaceab5191799869dc08d988c13e8e477ee78bebe9db7d28341e66ecf8` |
| `raw/web/media/wikimedia-2026-category-overhead-power-lines-czechia.html` | Wikimedia Commons | https://commons.wikimedia.org/wiki/Category:Overhead_power_lines_in_Czechia | HTML capture | Cited by `wiki/cs/vedeni-a-kabely.md` and listed in `wiki/references/images.md`. | `72bd5fa54cb20864a787009d0439ff06fd4ee03f85aa84c90fff4980baa32ac6` |
| `raw/web/media/wikimedia-2026-category-electricity-pylons-czech-republic.html` | Wikimedia Commons | https://commons.wikimedia.org/wiki/Category:Electricity_pylons_in_the_Czech_Republic | HTML capture | Listed in `wiki/references/images.md` as a media candidate category. | `c58a51756f17e88ba7010d4107c0669217b605ff39ae823dbe1445cd8413f7c9` |
| `raw/web/media/wikimedia-2026-category-high-voltage-overhead-power-lines-czech-republic.html` | Wikimedia Commons | https://commons.wikimedia.org/wiki/Category:High-voltage_overhead_power_lines_in_the_Czech_Republic | HTML capture | Listed in `wiki/references/images.md` as a media candidate category. | `d5f65960f387a27738969d0aa012c74b437e0a7b28927fcc74d6af84f9a37d38` |
| `raw/web/media/wikimedia-2026-category-electrical-substations-czech-republic-by-region.html` | Wikimedia Commons | https://commons.wikimedia.org/wiki/Category:Electrical_substations_in_the_Czech_Republic_by_region | HTML capture | Listed in `wiki/references/images.md` as a media candidate category. | `05034dc6fa2d7e64987f062065d814bfc2eb5c5ad91aa28635cbde6796248276` |

## Raw media copies

These files are copied from the currently curated `wiki/assets/photos/` files so the raw layer contains the image binaries used by the published pages. The Wikimedia file pages above remain the license and attribution source of record.

| Raw file | Current published copy | Source metadata page | SHA-256 |
| --- | --- | --- | --- |
| `raw/media/wikimedia/czech-electricity-meter-and-fuse-box.jpg` | `wiki/assets/photos/czech-electricity-meter-and-fuse-box.jpg` | `raw/web/media/wikimedia-2026-file-czech-electricity-meter-and-fuse-box.html` | `360aab81ad76c34f9d0cbad1946eee4bf1180a0927cb3b13a1181a1f0ca93c69` |
| `raw/media/wikimedia/smichov-rozvodna-110-kv.jpg` | `wiki/assets/photos/smichov-rozvodna-110-kv.jpg` | `raw/web/media/wikimedia-2026-file-smichov-rozvodna-110-kv.html` | `4cc860af2f4e3951539c719472fed59aeab37dbae11a793df7576a493d16e6ec` |
| `raw/media/wikimedia/krupa-stozarova-trafostanice.jpg` | `wiki/assets/photos/krupa-stozarova-trafostanice.jpg` | `raw/web/media/wikimedia-2026-file-krupa-stozarova-trafostanice.html` | `2a8f86b900117a7305da638c34c3f1a534b7f97d56d7e54f8aa28bb5a9e35f0a` |

## Rejected download attempts

Do not store rejected downloads in `raw/`; record only the failed URL and reason here.

| Publisher | Original URL | What happened | Follow-up |
| --- | --- | --- | --- |
| EG.D | https://www.egd.cz/sites/default/files/2024-02/egd_2024_technicke_podminky_provedeni_trafostanic_04.pdf | URL again returned an EG.D HTML page, not a PDF. The downloaded wrong-content file was deleted. | Do not cite this as captured raw evidence. Find a valid current source for transformer-station technical requirements before regenerating `wiki/cs/transformovny.md` or the transformer-station section of `wiki/cs/cesta-elektriny.md`. |

## Remaining provenance gaps before regeneration

- The existing Czech pages still contain some general explanatory prose that should be regenerated from extracted claim notes, not copied forward from `wiki/cs/`.
- `wiki/cs/cesta-elektriny.md` and `wiki/cs/transformovny.md` cite EG.D transformer-station technical conditions, but there is no valid raw PDF capture for that cited URL.
- Detailed distinctions between `vypínač`, `odpínač` and `odpojovač`, voltage-level definitions, and grounding terminology remain marked with `TODO: overit` in the wiki and should not be promoted without new source-backed claim notes.
