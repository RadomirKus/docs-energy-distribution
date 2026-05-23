# Repository Guidelines

## Project Structure & Module Organization

This is a fresh documentation repository for a wiki about energy distribution in the Czech Republic.

Current structure:

- `README.md` contains the project overview.
- `AGENTS.md` contains contributor and agent instructions.

Recommended future structure:

- `cs/` for Czech source pages.
- `en/` for English translations.
- `assets/photos/` for real-world photos of equipment.
- `assets/diagrams/` for explanatory diagrams and technical illustrations.
- `references/` for source notes, standards, source registers, and link inventories used during writing.

Czech content is the source of truth. English pages should follow the Czech version and should not introduce independent technical meaning.

## Content Scope

Initial documentation should explain how electricity distribution works in the Czech Republic, with emphasis on hardware used in the distribution system and its purpose.

Prioritize practical hardware topics first:

- conductors, cables, and overhead lines;
- transformers and substations;
- breakers, disconnectors, fuses, and protection devices;
- meters, switchboards, and service connections;
- grounding, safety zones, and fault protection.

The wiki may later expand into related energy-distribution topics, including:

- distribution companies and their service territories;
- regulated distribution prices, tariff categories, and customer-facing billing concepts;
- connection processes for consumers, producers, storage, and local distribution systems;
- electricity-market institutions where they affect distribution customers;
- regulatory bodies, legislation, technical standards, and operating rules.

Use Czech terminology first, with English equivalents where helpful.

## Sources & References

Prefer primary and authoritative sources. Use secondary sources only for plain-language context, and verify technical or regulatory claims against primary material before publishing.

Recommended starting points:

- Energeticky regulacni urad (ERU): price decisions, regulated energy prices, licenses, rules, consumer guidance.
- Ministerstvo prumyslu a obchodu (MPO): energy legislation, policy, and official state context.
- CEZ Distribuce: connection conditions, PPDS, outage/customer information, technical requirements.
- EG.D: connection conditions, technical requirements, transformer-station requirements, customer documentation.
- PREdistribuce: PPDS, connection processes, technical rules, Prague-area distribution information.
- CEPS: transmission-system context, balancing services, and interfaces between transmission and distribution.
- OTE: electricity-market data, market reports, supplier switching and settlement context.
- EU and Czech legislation portals: laws, decrees, network codes, and directly applicable EU regulations.
- Czech technical standards and PNE references: cite names and numbers where relevant, but do not reproduce copyrighted standard text.

Keep a short source note in each Czech page or in a matching file under `references/`. Record source title, publisher, URL, access date, and what claim or diagram it supports.

## Images & Media

Use real photos of hardware whenever they help beginners recognize equipment in the field. Prefer images that show the actual object clearly, such as pole-mounted transformers, kiosk substations, overhead-line hardware, cable cabinets, meters, switchboards, fuses, disconnectors, breakers, warning signs, and grounding equipment.

Only use media with clear permission or compatible licenses. Good sources include original project photos, distributor press/media materials with explicit reuse terms, Wikimedia Commons files with compatible licenses, and public-domain or openly licensed government/EU material.

For every image, record:

- source URL or local origin;
- author or rights holder;
- license and required attribution;
- date accessed or date photographed;
- a Czech caption explaining what the reader should notice.

Do not use images from random web pages, vendor catalogs, news sites, or social media unless the license clearly permits reuse. Avoid photos that expose private property details, personal data, license plates, access codes, or unsafe work practices without context.

## Build, Test, and Development Commands

No build system or test runner is currently configured.

Useful commands:

- `git status` checks pending changes.
- `git diff` reviews local edits.
- `git log --oneline` reviews commit history.

If a static-site generator or wiki tool is added later, document its commands in `README.md` and update this guide.

## Writing Style & Naming Conventions

Write source pages in Czech. Keep language clear, technical, and suitable for readers learning the distribution system.

Use Markdown with concise headings, short paragraphs, and diagrams where they clarify physical equipment or system flow.

Recommended naming:

- Czech pages: `cs/distribucni-soustava.md`
- English pages: `en/distribution-system.md`
- Assets: `assets/transformator-vn-nn.svg`

Prefer descriptive lowercase filenames with hyphens.

## Translation Guidelines

Create or update Czech content first. Translate to English only after the Czech page is stable.

English translations should preserve structure, terminology, diagrams, and warnings from the Czech source. When terminology differs between Czech practice and English usage, briefly note both terms.

## Testing Guidelines

There are no automated tests yet.

For documentation changes:

- Check Markdown rendering.
- Verify internal links.
- Verify image paths, captions, and attribution.
- Confirm Czech and English pages match in meaning.
- Validate technical claims against reliable Czech or EU energy-sector sources.
- Check whether tariff, company, legal, and regulatory information is current at the time of editing.

## Commit & Pull Request Guidelines

The repository currently has only an initial commit, so no detailed convention exists yet.

Use clear imperative commit messages, for example:

- `Add Czech overview of distribution grid`
- `Document low-voltage service connection`
- `Translate transformer page to English`

Pull requests should include a short summary, affected pages, source references for technical claims, and screenshots when diagrams or rendered pages change.

## Agent-Specific Instructions

Before editing, inspect `git status` and read relevant Czech source pages first. Keep Czech as the authoritative version. Do not invent technical claims without marking them for verification or citing a reliable source.

When adding pages, start with the Czech source page and add references at the same time. For time-sensitive topics such as tariffs, prices, service territories, active companies, laws, and regulatory decisions, verify current information from official sources before writing. Mark uncertain material with `TODO: overit` rather than presenting it as fact.

When adding images, prefer real field photos over decorative graphics. Confirm reuse rights, add attribution, and do not include unsafe or privacy-sensitive imagery without explanatory context.
