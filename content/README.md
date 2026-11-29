# Content

Everything in this folder is **data, not code**. It is the only part of the
site edited without touching Python, and it is what the editor at
<https://azsco.systems/admin/> writes to.

## How a product reaches the live site

```
  /admin/  ──commit──▶  content/products/<slug>.json
                              │
                   "Build site" workflow runs tools/build.py
                              │
                   tools/verify.py checks the result
                              │
              commits the regenerated HTML ──▶ GitHub Pages
```

A save takes a minute or two to appear. That delay is the cost of the pages
being static files rather than database queries — which is also why they load
as fast as they do and why search engines index them properly.

If the workflow fails, **nothing is published**: the live site stays on its
last good version and the Actions tab shows what was wrong.

## products/

One JSON file per product. The filename is the slug, and the slug is the URL:
`ip-bullet-camera-4k.json` becomes `/products/ip-bullet-camera-4k/` and
`/ar/products/ip-bullet-camera-4k/`.

| Field | Required | Notes |
| --- | --- | --- |
| `slug` | yes | lowercase, digits, single hyphens. Changing it changes the URL. |
| `published` | — | `false` hides the product without deleting it |
| `order` | — | lower sorts first; the originals are numbered in tens so a new one can go between two without renumbering |
| `featured` | — | `true` shows it on the home page |
| `cat` | yes | one of the slugs in `CATEGORIES` in `tools/build.py` |
| `icon` | — | one of the keys in `I` in `tools/build.py`; defaults to `shield` |
| `name_en` / `name_ar` | yes | |
| `kind_en` / `kind_ar` | — | the one-line type under the name |
| `blurb_en` / `blurb_ar` | yes | also the search-result description |
| `highlights` | — | list of `{"en": "...", "ar": "..."}` |
| `specs` | — | list of `{"label_en","label_ar","value_en","value_ar"}` |

Arabic is not optional. A product with no Arabic falls back to English on the
Arabic site, which looks broken to half the audience — and `verify.py` blocks
a publish that is missing an Arabic name or description.

## Adding a category

Categories live in `CATEGORIES` in `tools/build.py`, because the site has to
know how to render one. Add it there and run `python3 tools/build.py`: the
dropdown in the editor is **generated** from that list, so the two cannot
drift apart.
