# Repository Guidelines

## Project Structure & Module Organization

This repository is an LLM-assisted wiki about energy distribution in the Czech Republic. It follows a Karpathy-style LLM wiki workflow combined with MkDocs publishing.

Current structure:

- `raw/` contains immutable source material for agents. Do not edit existing raw files.
- `raw/inbox/` is the temporary landing area for newly collected sources before classification.
- `raw/documents/` contains PDFs, official technical documents, forms, standards references, and distributor publications.
- `raw/web/` contains saved web pages, URL manifests, and web-only source records.
- `raw/media/` contains original media before license and attribution review.
- `raw/field-notes/` contains original field observations and human-provided context.
- `raw/manifests/` contains source-bundle inventories, download logs, and cross-source metadata.
- `wiki/` contains Markdown maintained by agents and rendered by MkDocs.
- `wiki/index.md` is the table of contents and first file agents should read for question answering.
- `wiki/log.md` is the append-only record of source documents added to or ingested into the wiki.
- `wiki/cs/` contains Czech publishable pages. Czech is the source of truth.
- `wiki/en/` is reserved for future English translations.
- `wiki/claims/` contains extracted source-backed claim notes.
- `wiki/assets/photos/` contains curated real-world photos used by published pages.
- `wiki/assets/diagrams/` contains explanatory diagrams and technical illustrations.
- `wiki/references/` contains source registries, image attribution, standards references, and link inventories.
- `mkdocs.yml` renders `wiki/` as the public static site.

## Content Scope

Initial documentation should explain how electricity distribution works in the Czech Republic, with emphasis on hardware used in the distribution system and its purpose.

Prioritize practical hardware topics first:

- conductors, cables, and overhead lines;
- transformers and substations;
- breakers, disconnectors, fuses, and protection devices;
- meters, switchboards, and service connections;
- grounding, safety zones, and fault protection.

The wiki may later expand into related energy-distribution topics, including distributor territories, regulated prices, tariff categories, connection processes, electricity-market institutions, regulatory bodies, legislation, technical standards, and operating rules.

Use Czech terminology first, with English equivalents where helpful.

## LLM Wiki Workflow

When ingesting source material:

1. Read `wiki/index.md` and relevant existing pages first.
2. Read the raw source from the appropriate `raw/` typed folder or the source registry entry from `wiki/references/`.
3. Extract supported facts into `wiki/claims/`.
4. Update Czech pages in `wiki/cs/` only with sourced claims or `TODO: overit` markers.
5. Connect related pages using normal Markdown links for MkDocs. Claim notes may also use `[[wiki-links]]` for agent navigation.
6. Update `wiki/index.md` when pages or major concepts are added.
7. Append a dated entry to `wiki/log.md` only when source documents or raw materials are added to or ingested into the wiki.

Never modify existing files under `raw/` except when the user explicitly asks to add new raw material. If a raw source is obsolete, add a newer source and record the relationship in `wiki/log.md` or `wiki/references/sources.md`.

Never keep failed downloads in `raw/`. Validate downloaded files before storing them as sources. If a URL returns a not-found page, login page, cookie banner, or wrong content type, delete that file and record only the failed URL and reason in a manifest.

## Sources & References

Prefer primary and authoritative sources. Use secondary sources only for plain-language context, and verify technical or regulatory claims against primary material before publishing.

Recommended starting points:

- Energetický regulační úřad (ERÚ): price decisions, regulated energy prices, licenses, rules, consumer guidance.
- Ministerstvo průmyslu a obchodu (MPO): energy legislation, policy, and official state context.
- ČEZ Distribuce: connection conditions, PPDS, outage/customer information, technical requirements.
- EG.D: connection conditions, technical requirements, transformer-station requirements, customer documentation.
- PREdistribuce: PPDS, connection processes, technical rules, Prague-area distribution information.
- ČEPS: transmission-system context, balancing services, and interfaces between transmission and distribution.
- OTE: electricity-market data, market reports, supplier switching and settlement context.
- EU and Czech legislation portals: laws, decrees, network codes, and directly applicable EU regulations.
- Czech technical standards and PNE references: cite names and numbers where relevant, but do not reproduce copyrighted standard text.

Keep source notes in `wiki/references/` or `wiki/claims/`. Record source title, publisher, URL or raw filename, access date, and what claim or diagram it supports.

## Images & Media

Use real photos of hardware whenever they help beginners recognize equipment in the field. Prefer images that show the actual object clearly, such as pole-mounted transformers, kiosk substations, overhead-line hardware, cable cabinets, meters, switchboards, fuses, disconnectors, breakers, warning signs, and grounding equipment.

Only use media with clear permission or compatible licenses. Good sources include original project photos, distributor press/media materials with explicit reuse terms, Wikimedia Commons files with compatible licenses, and public-domain or openly licensed government/EU material.

For every image, record:

- source URL or local origin;
- author or rights holder;
- license and required attribution;
- date accessed or date photographed;
- Czech caption explaining what the reader should notice.

Do not use images from random web pages, vendor catalogs, news sites, or social media unless the license clearly permits reuse. Avoid photos that expose private property details, personal data, license plates, access codes, or unsafe work practices without context.

## Build, Test, and Development Commands

Useful commands:

- `git status` checks pending changes.
- `git diff` reviews local edits.
- `python3 -m venv .venv` creates a local Python environment.
- `. .venv/bin/activate` activates the local environment.
- `pip install -r requirements.txt` installs MkDocs Material.
- `mkdocs serve` previews the rendered wiki.
- `mkdocs build --strict` validates and builds the static site.

## Writing Style & Naming Conventions

Write source pages in Czech. Keep language clear, technical, and suitable for readers learning the distribution system.

Use Markdown with concise headings, short paragraphs, and diagrams where they clarify physical equipment or system flow.

Recommended naming:

- Czech pages: `wiki/cs/distribucni-soustava.md`
- English pages: `wiki/en/distribution-system.md`
- Claim notes: `wiki/claims/distribucni-soustava.md`
- Assets: `wiki/assets/diagrams/transformator-vn-nn.svg`

Prefer descriptive lowercase filenames with hyphens.

## Translation Guidelines

Create or update Czech content first. Translate to English only after the Czech page is stable.

English translations should preserve structure, terminology, diagrams, and warnings from the Czech source. When terminology differs between Czech practice and English usage, briefly note both terms.

## Testing Guidelines

For documentation changes:

- Check Markdown rendering with `mkdocs build --strict`.
- Verify internal links.
- Verify image paths, captions, and attribution.
- Confirm Czech and English pages match in meaning when English exists.
- Validate technical claims against reliable Czech or EU energy-sector sources.
- Check whether tariff, company, legal, and regulatory information is current at the time of editing.
- Confirm `wiki/index.md` is updated when pages change, and `wiki/log.md` is updated only when source documents are added or ingested.

## Commit & Pull Request Guidelines

Use clear imperative commit messages, for example:

- `Add Czech overview of distribution grid`
- `Document low-voltage service connection`
- `Reorganize wiki source workflow`

Pull requests should include a short summary, affected pages, source references for technical claims, and screenshots when diagrams or rendered pages change.

## Agent-Specific Instructions

Before editing, inspect `git status`, read `wiki/index.md`, and read relevant Czech source pages first. Keep Czech as the authoritative version. Do not invent technical claims without marking them for verification or citing a reliable source.

For time-sensitive topics such as tariffs, prices, service territories, active companies, laws, and regulatory decisions, verify current information from official sources before writing. Mark uncertain material with `TODO: overit` rather than presenting it as fact.

When adding images, prefer real field photos over decorative graphics. Confirm reuse rights, add attribution, and do not include unsafe or privacy-sensitive imagery without explanatory context.
