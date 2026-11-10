# library-query

> Ask your library a question. Get the document, the page, and the passage back.

A working library is silent. Hundreds of PDFs and EPUBs sit on disk, each
holding hundreds of pages, and none of them can answer a question. When the
question is "where did I read about this?", the only tool is memory and
Ctrl+F, file by file, page by page.

library-query makes the library answer. It extracts every supported file
into chunks, with real page numbers for PDFs and EPUBs, embeds them into a Qdrant index (local by default),
and turns a plain-language question into a ranked list of places: which
document, which page (for PDFs and EPUBs), and the exact passage that matches. Setup is one
Docker container and one `.env` file; indexing a changed library touches
only the files that changed.

The result is a search layer you own. The tool reads your folder and does not
write to it unless you run one of two opt-in commands. It returns evidence
to read, not answers to trust, and any AI agent can call it from a terminal
and cite real pages and passages instead of guessing.

## Map

| If you want to | Read |
|---|---|
| The situation that produced this tool, and what it refuses to do | [Context](Context) |
| How indexing and retrieval work, stage by stage | [Architecture](Architecture) |
