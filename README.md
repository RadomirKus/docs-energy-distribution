# docs-energy-distribution

LLM-assisted wiki about electricity distribution in the Czech Republic.

The repository follows a Karpathy-style LLM wiki workflow: immutable source material goes into `raw/`, agent-maintained Markdown goes into `wiki/`, and MkDocs renders the curated wiki as a static website.

Czech pages are the source of truth. English translations can be added later after the Czech pages are stable.

## Architecture

```text
raw/           immutable source material for agents
wiki/          generated/maintained Markdown knowledge base
wiki/index.md  table of contents for agents and readers
wiki/log.md    append-only log of documents added to the wiki
mkdocs.yml     renders wiki/ as a static website
AGENTS.md      canonical instructions for contributors and agents
```

Important subdirectories:

- `raw/inbox/` - temporary landing area for newly collected sources before classification.
- `raw/documents/` - PDFs, official technical documents, forms, standards references, and distributor publications.
- `raw/web/` - saved web pages, URL manifests, and web-only source records.
- `raw/media/` - original media before license and attribution review.
- `raw/field-notes/` - original field observations and human-provided context.
- `raw/manifests/` - source-bundle inventories, download logs, and cross-source metadata.
- `wiki/cs/` - Czech publishable pages.
- `wiki/en/` - future English translations.
- `wiki/claims/` - extracted source-backed claim notes used by agents.
- `wiki/assets/` - curated photos and diagrams used by pages.
- `wiki/references/` - source registry and image attribution.

## Workflow

1. Add new material to `raw/inbox/`, then classify it into `raw/documents/`, `raw/web/`, `raw/media/`, `raw/field-notes/`, or `raw/manifests/`.
2. Ask an agent to ingest the source.
3. The agent extracts supported claims into `wiki/claims/`.
4. The agent updates Czech pages in `wiki/cs/`.
5. The agent updates `wiki/index.md` when pages or major concepts change.
6. If the work adds or ingests source documents into the wiki, append a dated source-ingestion entry to `wiki/log.md`.
7. MkDocs renders `wiki/` for browsing.

This supports two reading modes:

- humans browse the rendered MkDocs site;
- agents answer questions by reading `wiki/index.md`, pages, claim notes, and references.

## What `wiki/log.md` Is For

`wiki/log.md` is not a general agent activity log. Use it strictly to record documents or source materials that were added to, ingested into, or used as a basis for the wiki.

A typical entry should include the date, source title or raw filename, publisher or origin, affected wiki pages, and any follow-up verification needed.

## Local Preview

Create or use the project virtual environment:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Run the rendered wiki:

```sh
.venv/bin/mkdocs serve
```

Open:

```text
http://127.0.0.1:8000/
```

Strict build:

```sh
.venv/bin/mkdocs build --strict
```

You can also activate the venv first if you prefer:

```sh
. .venv/bin/activate
mkdocs serve
```

## First Content Axis

Start with `wiki/cs/cesta-elektriny.md`. It explains the physical path of electricity:

1. výrobna,
2. přenosová soustava,
3. předávací transformovna,
4. distribuční vedení,
5. distribuční trafostanice,
6. nízké napětí,
7. přípojková skříň,
8. elektroměrový rozvaděč,
9. domovní rozvaděč a spotřebiče.

Regulatory, tariff and legal pages belong in later phases and must be verified from current official sources.

## Source And Media Rules

Prefer official Czech, EU, and distribution-company sources. Do not publish unsupported technical claims; mark uncertain material as `TODO: overit`.

Use real hardware photos where they help readers recognize equipment. Every published image must have source URL or origin, author or rights holder, license, attribution, access date or photo date, and a Czech caption.

## Download Validation

Do not keep failed downloads in `raw/`. If a source URL returns a not-found page, login page, cookie/captcha page, or the wrong content type, delete the file and record the failed URL in a manifest with the reason it was rejected.
