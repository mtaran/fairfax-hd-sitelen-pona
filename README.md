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
[SIL Open Font License 1.1](OFL.txt). They are re-hosted here **unmodified**.
This repository is not affiliated with Kreative Software.
