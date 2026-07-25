# Fairfax HD — sitelen pona font, browser-hosted

Re-hosts [Kreative Software's **Fairfax HD**](https://www.kreativekorp.com/software/fonts/fairfaxponahd/)
family so the fonts are directly linkable from any web page, plus a small demo
page served via GitHub Pages.

**Live demo:** https://mtaran.github.io/fairfax-hd-sitelen-pona/

## What's included

Each build is provided as WOFF2, WOFF, and TTF under [`fonts/`](fonts/):

| Font | Purpose |
| --- | --- |
| **Fairfax Pona HD** | Auto-transcribes *sitelen Lasina* (Latin) → *sitelen pona* via OpenType contextual features. Best for writing toki pona. |
| **Fairfax Pula HD** | Same transcription with rounded (*pula*) glyph forms. |
| **Fairfax HD** | Base font; sitelen pona glyphs live in the Private Use Area, Latin stays Latin. |
| **Fairfax Micro** | Minimal subset of Fairfax HD: only the UCSUR sitelen pona block (U+F1900–U+F19FF) plus the whitespace its layout needs (space, ZWJ, U+3000). No Latin glyphs, so it can sit first in any font stack and everything else falls through. ~58 KB as WOFF2. |

## Use it

```html
<style>
@font-face {
  font-family: "Fairfax Pona HD";
  src: url("https://mtaran.github.io/fairfax-hd-sitelen-pona/fonts/FairfaxPonaHD.woff2") format("woff2");
  font-display: swap;
}
.sitelen-pona {
  font-family: "Fairfax Pona HD", monospace;
  font-feature-settings: "calt" 1, "liga" 1;
}
</style>

<p class="sitelen-pona">toki pona li pona tawa mi</p>
```

Typing toki pona in the Latin alphabet renders as sitelen pona automatically —
the contextual alternates (`calt`) and ligatures (`liga`) do the transcription.

## License

The fonts are © 2017–2020 Kreative Software and released under the
[SIL Open Font License 1.1](OFL.txt). The three HD builds are re-hosted here
**unmodified**; Fairfax Micro is a subset build derived from Fairfax HD under
the same license. This repository is not affiliated with Kreative Software.
