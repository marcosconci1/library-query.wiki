# Context

## Situation

A personal library grows one file at a time. Papers land as PDFs, books
arrive as EPUBs, notes accumulate as markdown. After a few years the
library holds thousands of documents and thousands of pages, all readable
by hand and invisible to search. Operating systems search filenames. The
content inside the files stays dark.

## Complication

Answering tools respond with generated prose, which can hide where a
claim came from and invite trusting a paraphrase. Filename search never
reaches the text inside the files. Per-document chat tools handle one PDF
at a time, so a question across the whole folder means opening every
file. And hosted document services mean uploading the library to someone
else's server, which a private collection may not allow.

The missing shape is smaller than all of these: a locator. When you ask
"where did I read about X?", the useful answer is not an essay. It is a
ranked list of documents, pages, and passages you can open and read
yourself.

## Resolution

library-query is that locator. It indexes a local folder into a Qdrant
instance (local by default, though `QDRANT_URL` can point elsewhere), turns plain-language questions into ranked places
(document, page for PDFs and EPUBs, passage), and returns evidence to read rather than
answers to trust. It ships as a single tool with a terminal interface and
a machine-readable output mode, so a coding agent can call it and cite
real pages and passages. Page numbers exist for PDFs and EPUBs; Markdown and text results point to the document and passage. Chunk text, and query text at search time, is sent to the
configured embeddings endpoint, which may be remote. Qdrant may be remote
too if configured that way.

## What it refuses to do

- It does not answer questions with generated prose. It returns places to
  read; the reader decides what the text means.
- It does not modify the library. Indexing and querying do not write to
  the library folder; the only writers are two opt-in commands that
  update only generated or managed-marked content.
- It has no hosted component of its own. Beyond the embeddings and Qdrant
  endpoints you configure, it makes no network calls of its own.
- It does not require Zotero, a specific OS, or a subscription. The
  bibliography integration is optional input, not a dependency.
