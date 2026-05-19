# iframe Canvas demo

Live demonstration of the Chrome `color-scheme` mismatch bug that breaks transparent iframe overlays on dark-themed host pages.

Two iframes, same `child.html`, same transparent body. The left iframe has no `color-scheme` set on the element — Chrome paints an opaque white Canvas behind it because the parent is dark and the iframe document defaults to light. The right iframe sets `color-scheme: light` explicitly — no mismatch, no Canvas, transparent.

## Run locally

```
python3 -m http.server 8000
open http://localhost:8000
```

Or any static server.

## Deploy

Render Static Site, build command empty, publish directory `.`.

## See also

[Full write-up on Medium](https://danielrusnok.medium.com)
