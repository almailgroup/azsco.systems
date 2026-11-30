# Brand artwork

`AZSCO_Systems_Logo_source.png` is the official AZSCO Systems lockup exactly as
it was supplied: 1080 × 608, RGBA, transparent background. The ink occupies the
box (59, 146) – (1013, 463), so the artwork itself is 954 × 317, an aspect of
almost exactly 3 : 1.

Everything the site ships is derived from that one file, so it is kept here
rather than only in its rendered sizes:

| Derived file | Size | How |
|---|---|---|
| `assets/img/AZSCO_Systems_Logo.png` | 602 × 200 | ink box, trimmed and resampled, 64-colour palette |
| `assets/img/AZSCO_Systems_Logo_white.png` | 602 × 200 | the same, alpha kept, RGB repainted white, for dark backgrounds |
| `assets/img/favicon-32.png` | 32 × 32 | the keyhole-A mark alone, crop (0, 0, 140, 150) of the trimmed artwork |
| `assets/img/favicon-192.png` | 192 × 192 | same crop |
| `assets/img/apple-touch-icon.png` | 180 × 180 | same crop on an opaque white field |
| `assets/img/og-share.jpg` | 1200 × 630 | the white lockup over the dark share card |

The crop for the icons stops at y = 150 on purpose: the wordmark band runs from
y 27 to 147 and the S Y S T E M S band from y 175 to 200, so a taller crop bleeds
the top of "S Y" into the favicon.

If the logo is ever reissued, replace the source file and regenerate the six
derived files rather than editing them.
