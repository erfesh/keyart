# Keyart

**One layered template in. Artwork for every size out.**

Keyart is a prototype of an artwork template engine for streaming and media catalogs. A designer defines a key art layout once: the artwork, gradient, masked tint with a blend mode, logo and title rules. The engine then renders that design for every title and every size, and checks that each title stays readable.

![Keyart editor rendering one template at four sizes](docs/editor.png)

## Why

Every title in a streaming catalog needs artwork in many shapes: a wide hero banner, a tall poster, a square tile and a vertical story. Rebuilding one design by hand for every title and every size is slow, repetitive and easy to get wrong. Keyart turns the design into data, so code can produce the variations and people can spend their time on the design itself.

## What it does

- **Layered compositing.** Artwork (cover fit), a bottom gradient, a tint drawn through a radial mask with a chosen blend mode (multiply, screen, overlay, color, soft light), a logo and a title. Each layer can be toggled to show how the final image is built.
- **One template, four sizes.** Hero 16:9, poster 2:3, tile 1:1 and story 9:16, each with its own title anchor and safe area.
- **Auto-fit type.** Titles shrink and wrap to at most two lines inside the safe area.
- **Contrast check.** The renderer samples the pixels behind the title, calculates the WCAG contrast ratio against white text, and can deepen the gradient automatically until the title passes AA (4.5:1).
- **Template as JSON.** The current design is shown as a live JSON template, along with the API request a production tool would send.
- **Batch rendering.** One click renders the whole sample catalog at every size and reports pass and fix counts.

![Batch render of the sample catalog](docs/batch.png)

## Try it

Open `index.html` in a browser. It has no build step and no dependencies, apart from Google Fonts.

All titles and artwork are invented samples, drawn procedurally in code.

## How it works

```
Template (JSON)  +  Title data (catalog API)
        │
        ▼
  Renderer: composite layers per size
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
