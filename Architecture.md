# Architecture

library-query has four stages: extract, chunk, embed, and locate. Each
stage is one module in `src/library_query/`, and the pipeline between
them is plain function calls, no queue, no service.

```mermaid
flowchart LR
    F["Files on disk"] -->|"extract: page anchors for PDF, section anchors for EPUB"| C["Chunks with source anchors where available"]
    C -->|"embed: configured endpoint"| Q["Qdrant collection"]
    Q -->|"query: ranked passages"| R["Places: doc · page · passage"]
```

## Extraction and identity

`extract.py` reads each supported file into source-anchored blocks. PDFs
go through PyMuPDF, so every chunk keeps the page range it was extracted
from (counted from 1 in the file), plus the outline section path. When a
PDF declares a real page-label scheme (front matter numbered in roman,
say), the chunk also keeps the printed page label; a PDF that just
numbers every page with its own index gets no printed label, because it
adds nothing. EPUBs go through PyMuPDF too, but they have no pages: a
chunk keeps the section number in the spine instead, and queries report
`section N` rather than a page. Markdown and plain text carry no anchor;
timestamped transcript headings in Markdown are split into separate
blocks.

`ledger.py` gives every document a stable identity: a SHA-256 content
hash. The identity is `doc_<hash>`, and the path is just the document's
current location. This is why indexing is incremental: the ledger
records content hashes, so a re-index touches only new and changed
files. Rename a file and it keeps its identity; edit it and it becomes a
new revision.

## Chunks and the index

`extract.py` chunks pages with an overlap, so a passage that crosses a
boundary appears complete in at least one chunk. `store.py` embeds chunk
text through the configured embeddings endpoint (which may be remote) and upserts the
vectors into Qdrant (local by default, or wherever `QDRANT_URL` points), batched by wire size so large libraries index in
predictable requests.

Queries go the same way: the question becomes an embedding, Qdrant
returns nearest chunks, and the tool groups them back into documents and
pages. The question text goes to the same embeddings endpoint. An opt-in
retrieval cache (`cache.py`, off by default) stores query embeddings and
raw candidates in `retrieval-cache.sqlite3` under the cache directory;
the `cache clear` command resets it.

## The CLI surface

`cli.py` exposes one command family, including `index`, `query`,
`research`, `status`, `browse`, `plan-layout`, `sync-zotero-notes` and
several inspection commands. Read commands do not write to the library
folder; the two writers (`browse --write` and `sync-zotero-notes`) check
for managed or generated markers before touching any file. `layout_plan.py` and `readiness.py` support the shelf layout
checks, and `zotero.py` reads an optional Better BibTeX export for
citation metadata.
