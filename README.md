# Pattern Studio

Make seamless repeat patterns and tile-style rugs at real print size, in the browser.

**[Open the live demo](https://m1st3r4nd3rs0n.github.io/pattern-studio/)**

![Pattern Studio](shot.webp)

- **Patterns:** dots, scales, Greek key, terrazzo and more, or upload your own motif. Repeat as grid, half-drop, brick or mirror.
- **Rugs:** tile fields, borders, colours, wear effects and a logo, at the size you type in centimetres.
- **Export:** SVG and PDF, with bleed. Rug PDFs are raster with no embedded fonts, so they load in strict print software.

Everything runs in the page. Your images are never uploaded. It is one `index.html`; the PDF and ZIP libraries and the fonts load from public CDNs.

## Run it locally

```sh
python3 -m http.server 8802
```

Then open http://localhost:8802.

MIT licence.
