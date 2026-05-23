# Raw Material

This directory is the immutable source layer for the LLM wiki workflow.

Use `raw/inbox/` for newly collected material. After a source is classified, move it into the appropriate typed folder and ingest it into `wiki/claims/`, `wiki/references/`, and `wiki/cs/` as needed.

Do not rewrite, summarize, clean up, or normalize existing raw files. If a source is superseded, add the newer source as a separate file and record the relationship in `wiki/log.md` or `wiki/references/sources.md`.

## Subdirectories

- `inbox/` - temporary landing area for newly collected sources before classification.
- `documents/` - PDFs, DOCX files, official technical documents, standards references, forms, and distributor publications.
- `web/` - saved web pages, HTML captures, URL manifests, and web-only source records.
- `media/` - original photos, screenshots, diagrams, and other media before publication review.
- `field-notes/` - original human notes from field observations, interviews, or local context.
- `manifests/` - source bundles, collection inventories, download logs, and cross-source metadata.

Curated, publishable content belongs in `wiki/`, not `raw/`.
## Download Validation Rule

Do not keep failed downloads in `raw/`. Before storing a downloaded file as source material, verify that it is the intended content, not a 404 page, login page, cookie banner, search result, or other error page.

If a URL fails, record the failed URL and reason in a manifest under `raw/manifests/`, but delete the downloaded error response.

