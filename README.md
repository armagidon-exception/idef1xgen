# Idef1xGen

![AI-assisted](https://img.shields.io/badge/AI--assisted-blue)

Draws IDEF1X diagrams from plain text. Runs in the browser, exports SVG, needs
no backend.

Type the model, press the button, drag the boxes around.

![IDEF1X Diagram Generator](docs/screenshot.png)

## Quick Start

    $ npm install
    $ npm run start

Open the URL webpack prints. For a static bundle:

    $ npm run build

The result lands in `build/`.

A hosted version is available at
[armagidon-exception.github.io/idef1xgen](https://armagidon-exception.github.io/idef1xgen).

## Markup

    Entity Category {
    +id: number
    name: string
    }

    Entity Book {
    +ISBN: string
    title: string
    ?year: number
    category_id: number FK -> Category.id
    }

    Relationship Book.author_id -> Author.id : "written by"

    Generalization Person {
    Student
    Employee
    } complete discriminator=Role

Attribute prefixes: `+` primary key, `?` optional, `*` singular relation. The
`FK -> Entity.attribute` clause creates a relation without a separate
`Relationship` line. Lines starting with `//` are comments. Cyrillic
identifiers are supported.

## How it works

1. `parser.ts` turns the markup into entities, attributes, relationships and
   generalizations. A syntax error reports the offending line.
2. `renderer.ts` places the boxes and draws connectors, cardinalities and the
   generalization marker.
3. `svgRenderer.ts` builds the SVG that is displayed and that the export button
   downloads.

Everything is kept as plain data, so the same model can be rendered to another
surface later.

## Notes

- Layout is deliberately simple: nodes are spread evenly and can be dragged
  afterwards.
- Zoom is handled with a CSS transform on the diagram container; the SVG itself
  stays at 100%.
- No server, no telemetry, no accounts. The page works offline once loaded.
- Font Awesome is bundled for the icons, `downloadjs` for the export.

## Limitations

- IDEF1X only. No Chen notation, no UML.
- The layout does not route edges around boxes, so crossings are possible.
- The model is not saved between reloads.
- Parsing is line based: one malformed line fails the whole diagram.

## TODO

- Save the model between reloads.
- Route connections around entity boxes.

## References

- IDEF1X (FIPS 184)
- [IDEF1X on Wikipedia](https://en.wikipedia.org/wiki/IDEF1X)

## License

GPL-3.0. See `LICENSE`.
