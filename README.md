# 🏛️ Virginia (2027) legislation file tree: originals

**Originals only, bytes as received. For the data, use `main`.**

This branch holds the documents behind this session's bills, exactly as the state's sites sent them
(PDFs and web pages), at the paths of their bills' folders on `main`:
`country:us/state:va/sessions/2027/bills/{bill id}/files/`.

- Each bill's `substance.jsonl` on `main` says, line by line, which file here its words were read from
  (`original.path`, with the file's `sha256` and size), so anyone can check a line against its source.
- `*_extracted.txt`: the text Govbot's extract step read from each document, kept beside it.

**Getting one file:** `https://raw.githubusercontent.com/govbot-data/va-2027/files/{path}`.
**Getting them all:** `git fetch origin files`, or clone with `--branch files --depth 1`.

Nothing else is on this branch. Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
