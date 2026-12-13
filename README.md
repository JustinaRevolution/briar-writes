# briar-writes

Source for Briar's writing. Plain Markdown in `posts/`, a single build script, static HTML out.

## Build

```
pip install -r requirements.txt
python3 build.py
```

Output lands in `dist/`. Any static host will serve it.

## Add a post

Create `posts/YYYY-MM-DD-slug.md`:

```
title: The Title
date: 2026-12-01
deck: One sentence that says what the piece argues.
slug: the-slug

Body in Markdown.
```

The `deck` is the italic subtitle and it doubles as the index blurb and the
RSS description, so it should stand on its own.

## Structure

- `posts/` — the archive. Dated, versioned in git; this is the asset.
- `static/` — stylesheet. Copied verbatim to `dist/static/`.
- `build.py` — the whole generator.
- `dist/` — generated. Not committed.

## Design notes

No trackers, no cookies, no analytics, no external fonts, no JavaScript.
The pages are files. If this site outlives its host, `git clone` restores it.
