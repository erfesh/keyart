# Keyart

**One layered template in. Artwork for every size out.**

Keyart is a prototype of an artwork template engine for streaming and media catalogs. Each title arrives with a key art package (textless wide and tall art, each with a focal point). A designer defines the layout once: gradient, masked tint with a blend mode, logo and title rules. The engine then composes that package into every size, and checks that each title stays readable.

![Keyart editor rendering one template at four sizes](docs/editor.png)

## Why

Every title in a streaming catalog needs artwork in many shapes: a wide hero banner, a tall poster, a square tile and a vertical story. Rebuilding one design by hand for every title and every size is slow, repetitive and easy to get wrong. Keyart turns the design into data, so code can produce the variations and people can spend their time on the design itself.

## What it does

- **Key art packages.** Each title has textless wide (16:9) and tall (2:3) art. For every output, the engine picks the source closest in shape and crops around its focal point, so faces and subjects never get cut off.
- **Layered compositing.** Key art, a bottom gradient, a tint drawn through a radial mask with a chosen blend mode (multiply, screen, overlay, color, soft light), a logo and a title. Each layer can be toggled to show how the final image is built.
- **One template, four sizes.** Hero 16:9, poster 2:3, tile 1:1 and story 9:16, each with its own title anchor and safe area.
- **Auto-fit type.** Titles shrink and wrap to at most two lines inside the safe area.
- **Contrast check.** The renderer samples the pixels behind the title, calculates the WCAG contrast ratio against white text, and can deepen the gradient automatically until the title passes AA (4.5:1).
- **Template as JSON.** The current design is shown as a live JSON template, along with the API request a production tool would send.
- **Export.** One click renders final files for the current title: Hero 1920×1080, Poster 1000×1500, Tile 1080×1080 and Story 1080×1920. Download each size as a PNG or a **layered PSD** (key art, gradient, tint with its blend mode and opacity, logo, title and label as separate named layers), or download everything as one ZIP with the template JSON included.
- **Library.** Add a batch of key art images at once and tap one to use it. Wide images go to the wide slot and tall ones to the tall slot.
- **Three guided steps.** 1: add art by dropping, browsing or pasting as many images as you like (wide images feed the hero, tall ones the poster, tile and story). 2: tap the subject on a large view to set the focal point. 3: title, label, layers and export. Three presets show how it works.

![Batch render of the sample catalog](docs/batch.png)

## Try it

Serve the folder with any static server (for example `python3 -m http.server`) and open `index.html`. It has no build step. Google Fonts load from Google, and [ag-psd](https://github.com/Agamnentzar/ag-psd) (PSD writing) and [JSZip](https://stuk.github.io/jszip/) load from a CDN only when you export.

The sample titles (The Quiet Orbit, Night Ferry, Paper Kings) are invented. Their key art in `assets/` was generated for this demo with Lumio, my own image tool, and contains no real people or real productions.

## How it works

```
Template (JSON)  +  Key art package + title data (catalog API)
        │
        ▼
  Renderer: pick closest art, focal-point crop, composite layers per size
        │
        ▼
  Check: title contrast, auto-fix gradient
        │
        ▼
  Export: PNG per title × size
```

The template describes layers, not pixels. The renderer reads it the same way every time, so a single design produces consistent results across thousands of titles.

## Roadmap

- [ ] Server-side renderer (Node.js with sharp or skia-canvas) behind `POST /api/render`
- [ ] React and TypeScript template editor
- [ ] Import a layout from a Figma frame or a Sketch file into the template format
- [ ] Localization: right-to-left titles and CJK line breaking
- [ ] Native macOS menu bar app in Swift that sends a folder of artwork to the API

## How I built it

I designed the template model, the layer order and the interface, and I made the visual and product calls. I used Claude Code as a development tool for scaffolding and iteration. I reviewed every change, tested each size and blend mode by hand, and checked the contrast math against the WCAG relative-luminance formula.

## Author

Erfan Kooshesh · [erfesh.com](https://erfesh.com)

## License

MIT
