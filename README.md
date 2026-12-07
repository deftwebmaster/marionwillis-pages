# marionwillis-pages

The site for https://marionwillis.com/: one page, Field Note 01 ("Design for what breaks.").

Plain static HTML with inline CSS and no JavaScript, build step or dependencies. The only
external request is Playfair Display from Google Fonts; without it the headings fall back to Georgia.

## Layout

| Path | What it is |
|---|---|
| `index.html` | The homepage: markup, copy and all styles |
| `404.html` | Not-found page (Cloudflare Pages serves it with a 404 status) |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | MW mark icons |
| `og-image.png` | 1200×630 social preview image |
| `_headers` | Cloudflare Pages headers |
| `notes/` | Archive of the previous homepage copy. **Not for publishing** |
| `README.md` | This file. **Not for publishing** |

## Preview locally

From this folder:

```
python3 -m http.server 8781 --bind 127.0.0.1
```

Then open http://127.0.0.1:8781/.

## Publishing

Not deployed yet. If this goes to a Cloudflare Pages project with the repo root as its output
directory, keep `notes/` and this README off the public site. The sibling projects do this with
a build command such as `rm -rf notes README.md`. As a backstop, `_headers` marks `/notes/*` as noindex.

## Editing

All copy is in `index.html`. Colors and fonts are CSS custom properties at the top of the
`<style>` block. The ten principles are an ordered list (`.principles`), and CSS counters draw
their numbers. If you change `og-image.png`, keep it at 1200×630.
