# Initial source bundle

- Collected: 2026-05-24
- Purpose: establish raw source-of-truth material for the first hardware-focused Czech wiki pages.
- Status: initial capture; detailed claim extraction still belongs in `wiki/claims/`.

## Downloaded sources

| Raw file | Publisher | Original URL | Source type | Intended use | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| `raw/web/distributors/cezdistribuce-2026-o-spolecnosti.html` | ČEZ Distribuce | https://www.cezdistribuce.cz/cs/o-spolecnosti | HTML capture | Plain-language explanation of how the distribution system works and how electricity reaches customers. | `fb4815310b28c6f6385b8a3f884b074f6c54cd89a80938cf1db8e80d19ccd1b3` |
| `raw/web/distributors/cezdistribuce-2026-distribucni-soustava.html` | ČEZ Distribuce | https://www.cezdistribuce.cz/cs/distribucni-soustava | HTML capture | Distribution-system context and official ČEZ Distribuce topic page. | `d8e284f32629b35d15457b76d28751a9a8508051a930c858682ef1b378bcdf3b` |
| `raw/web/distributors/cezdistribuce-2026-pripojovaci-podminky-nn.html` | ČEZ Distribuce | https://www.cezdistribuce.cz/cs/pro-zakazniky/potrebuji-vyresit/ceny-a-podminky/pripojovaci-podminky-nn/1 | HTML capture | Low-voltage connection, metering, main breaker, customer connection terminology. | `34091d3245a628fb3157b3287dc1b0b8cc12c7872401c67488cd0133d4ae7e77` |
| `raw/documents/distributors/egd-2024-pripojovaci-podminky-ee.pdf` | EG.D | https://www.egd.cz/sites/default/files/2023-12/egd_pripojovaci-podminky_ee_01_01_2024.pdf | PDF | EG.D connection conditions, metering and connection requirements. | `0115a859727234554e3a81f638acda0c023955a11ca0aba63d058355cc4e9218` |
| `raw/web/distributors/predistribuce-2026-ppds.html` | PREdistribuce | https://www.predistribuce.cz/cs/distribucni-sit/legislativni-predpisy/pravidla-provozovani-distribucni-soustavy/ | HTML capture | PPDS discovery page and Prague distribution-system rules context. | `3307fad8cce27501bd4e2748ba0a1a6c8228adad9021356cc3843f0dbef94c07` |
| `raw/web/distributors/predistribuce-2026-pripojeni-k-distribucni-soustave.html` | PREdistribuce | https://www.predistribuce.cz/cs/potrebuji-zaridit/zakaznici/pripojeni-k-distribucni-soustave/ | HTML capture | Connection process context for PREdistribuce territory. | `8dc59309f755752214d308d3877f4920ba16804da4285b4aaa51fe0a1dafb423` |
| `raw/web/regulators/eru-2026-cenove-vymery-elektrina-plyn.html` | ERÚ | https://eru.gov.cz/eru-vydal-cenove-vymery-kterymi-stanovi-regulovane-ceny-elektriny-plynu-na-rok-2026-0 | HTML capture | Later regulatory/tariff context, not primary for hardware v1. | `9340f1919d3fed5a961d3f1d20c7cd563a166e691ed5ef70a608a5b04b15bf20` |

## Rejected download attempts

Do not store rejected downloads in `raw/`; record only the failed URL and reason here.

| Publisher | Original URL | What happened | Follow-up |
| --- | --- | --- | --- |
| EG.D | https://www.egd.cz/sites/default/files/2024-02/egd_2024_technicke_podminky_provedeni_trafostanic_04.pdf | URL returned an EG.D HTML page titled `Nenalezeno`, not the expected PDF. The downloaded file was deleted. | Find the current public URL for EG.D transformer-station technical conditions before using this as source support. |

## Next ingestion tasks

- Extract claim notes from ČEZ Distribuce overview into `wiki/claims/cesta-elektriny.md`.
- Extract metering and service-connection terminology from ČEZ Distribuce and EG.D connection conditions.
- Find a valid current transformer-station technical conditions source from EG.D or another distributor.
- Download actual PPDS PDFs if the PREdistribuce page links to current files.
