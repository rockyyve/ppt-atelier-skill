# Editability and QA

Use this reference before authoring the PPTX and again before delivery.

## Native reconstruction rules

| Design element | Final PowerPoint representation |
|---|---|
| Titles, body copy, labels, numbers | Native text boxes |
| Color blocks, cards, backgrounds, dividers, borders | Native shapes and lines |
| Tables and business matrices | Native table or aligned native shapes and text |
| Data charts | Native charts when supported; otherwise native shapes with editable labels |
| Simple flows and diagrams | Native shapes and connectors |
| Distinctive icons | Separate transparent PNG assets |
| Complex illustration or texture | Separate transparent or cropped PNG asset |
| Full high-fidelity slide draft | Development reference only; never included as the final slide surface |

Prefer the representation that maximizes editability without creating obvious visual drift. A simple deterministic graphic should not become a bitmap merely because it appeared inside the design draft.

## Coordinate calibration

Use one consistent mapping per deck:

```text
ppt_x = image_x / image_width * slide_width
ppt_y = image_y / image_height * slide_height
ppt_w = image_w / image_width * slide_width
ppt_h = image_h / image_height * slide_height
```

Calibrate against shared margins, title baseline, major column boundaries, and bottom safe area. Do not independently eyeball every object if the design follows a grid.

## Blocking QA checklist

Record each item as PASS or FAIL in `qa/editability-report.txt`.

```text
[ ] Canvas is the required aspect ratio, normally 16:9.
[ ] Final PPTX opens and every slide renders.
[ ] Every slide was inspected individually at full size.
[ ] Overflow test reports no slide-canvas overflow.
[ ] There are no unintended overlaps, clips, or hidden labels.
[ ] One-line titles do not wrap unexpectedly.
[ ] All user-facing source text is native and editable.
[ ] Source rows, columns, numbers, and business relationships are preserved.
[ ] No complete high-fidelity draft image is used as a final slide background or overlay.
[ ] Tables, matrices, charts, lines, and simple geometry are native objects where practical.
[ ] Every raster asset appears in asset-manifest.json and has a clear reason for being raster.
[ ] Transparent PNG assets have alpha, transparent corners, clean edges, and sufficient resolution.
[ ] No asset is visibly stretched, blurred, or disproportionately scaled.
[ ] No placeholder, watermark, image-generated gibberish, or accidental label remains.
[ ] Palette, typography, radii, stroke widths, margins, and page markers are consistent.
[ ] Rendered slides match the approved design's hierarchy, spacing, and visual weight.
```

Any failure in this section blocks delivery.

## Visual comparison priorities

When perfect pixel equality conflicts with editability, preserve in this order:

1. Information structure and factual correctness.
2. Text editability and readability.
3. Alignment, spacing, and hierarchy.
4. Palette, typography, and component styling.
5. Decorative micro-detail.

Document any accepted decorative mismatch as non-blocking. Do not accept a factual, structural, overflow, or editability mismatch.

## Deliverable QA

Confirm that the final response links only to user-facing deliverables:

- final editable PPTX;
- preview montage or requested slide PNGs.

Keep builders, prompts, design drafts, manifests, and QA logs in the retained workspace unless the user asks for a production-source package.

