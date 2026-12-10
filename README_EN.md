# Classic ER Attribute Diagram Generator

A WorkBuddy skill with a deterministic Python renderer for classic black-and-white entity-attribute diagrams.

- Input workflow: WorkBuddy reads a thesis, database design document, ER diagram, or entity-attribute image, then prepares structured entity data.
- Output: one PNG, one SVG, and one editable Draw.io file per entity.
- Naming: displayed entity and attribute names must be Chinese; uppercase `ID` is the only permitted English token.
- Primary keys: exactly one underline per primary-key attribute.
- Layout: 1–4 attributes use one row below the entity. For 5 or more attributes, place one row above and one row below the entity. The upper row has `floor(N/2)` attributes; the lower row has `ceil(N/2)` attributes. Each row is independently centered.

## Preview

![Conversion demo](docs/images/conversion-demo.png)

![Layout rules](docs/images/layout-rules.png)

## Install in WorkBuddy

1. Download [`dist/classic-er-attribute-diagram-generator-workbuddy-skill-v1.1.1.zip`](dist/classic-er-attribute-diagram-generator-workbuddy-skill-v1.1.1.zip).
2. In WorkBuddy, open skill management and choose the upload/add-skill action.
3. Upload the ZIP and complete the platform's security review.
4. Upload a thesis, database document, or ER diagram in a new conversation and ask WorkBuddy to invoke this skill.

## Run the renderer locally

Python 3.10+ is required.

```bash
python -m pip install -r requirements.txt
python scripts/render_diagrams.py --input entities.json --output-dir diagram-output
```

Run the built-in tests:

```bash
python scripts/self_test_layout.py
python scripts/self_test_labels.py
python scripts/self_test_underline.py
```

The renderer consumes structured JSON; it does not parse DOCX/PDF/images itself. Document reading, OCR, and semantic extraction are orchestrated by WorkBuddy. See the Chinese [README](README.md) and [`SKILL.md`](SKILL.md) for full specifications.

## License

No license file is included yet. Do not assume redistribution or commercial-use permissions until the author adds an explicit license.