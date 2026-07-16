# Prompt Library

Use these templates as scaffolding. Replace placeholders with locked content and the interpreted role of each reference. Keep one prompt per option, slide, or asset so revisions remain targeted and traceable.

## 1. Three-direction planning

Before image generation, write three direction briefs derived from the content and audience. Do not mechanically reuse the same three styles for every deck.

All three directions must preserve the same facts and business logic while making different design arguments. Define each direction across this matrix:

```text
Direction name:
Core design idea:
Information composition and silhouette:
Typography hierarchy and rhythm:
Density and whitespace strategy:
Graphic metaphor and icon language:
Palette application and emphasis:
Native-PowerPoint reconstruction strategy:
Best fit:
Tradeoff:
```

Across A, B, and C, vary at least composition, typography, density, graphic language, and emphasis. Changing only colors, corner radii, or icon shapes does not count as a distinct direction.

Useful families include editorial grid, analytical matrix, executive minimalism, visual narrative, modular architecture, or diagram-led composition. Treat these as vocabulary, not fixed presets. Select concepts that fit the user's material.

## 2. High-fidelity design option

Run this once for A, B, and C using the same locked anchor-slide content and a different direction brief.

```text
Use case: productivity-visual
Asset type: one complete 16:9 enterprise presentation slide design option

Task:
根据用户提供的需求、内容和参考资料，为同一页 PPT 设计高保真方案 {option_letter}：{direction_name}。

Locked content truth:
- Slide purpose: {purpose}
- Exact title: "{title}"
- Exact subtitle: "{subtitle_or_none}"
- Exact content and labels: {exact_copy}
- Required rows, columns, groupings, sequence, and relationships: {information_structure}

Reference-role mapping:
{reference_role_mapping}

Preserve every structure-locked relationship and every content-truth item. Use style references only for the aspects assigned to them. Do not invent or delete business content.

This option's design argument:
- Core idea: {core_idea}
- Composition and page silhouette: {composition}
- Typography hierarchy and rhythm: {typography}
- Density and whitespace: {density}
- Graphic metaphor and icon language: {graphic_language}
- Palette application and emphasis: {palette}
- Intended audience impression: {audience_impression}

Differentiation requirement:
This option must be materially different from the other proposed directions in composition, typography, density, graphic language, and emphasis. It must not be a recolor or minor reskin.

Composition rules:
- Create one complete presentation page, edge to edge, with deliberate hierarchy and precise alignment.
- Use tables, matrices, charts, blocks, dividers, icons, and background accents only where they clarify the content.
- Keep the design feasible to rebuild with PowerPoint text boxes, shapes, lines, tables, charts, and separate PNG assets.

Constraints:
- Formal, polished presentation design for the stated audience.
- Do not make it look like a website, software dashboard, mobile app, or marketing poster.
- No browser chrome, buttons, navigation UI, device frame, mockup scene, watermark, or presentation-stage environment.
- No extra claims, labels, columns, rows, logos, or decorative text.
- Chinese text should be as legible as possible, but final wording will be rebuilt as editable text.
- Output one complete landscape slide image only.
```

## 3. Option comparison and approval request

Create a montage with A, B, and C at equal size and with neutral labels outside the slide canvases. Do not visually favor one option.

Present the options using this compact structure:

```text
A · {name}: {one-sentence rationale}
Strength: {strength}
Tradeoff: {tradeoff}

B · {name}: {one-sentence rationale}
Strength: {strength}
Tradeoff: {tradeoff}

C · {name}: {one-sentence rationale}
Strength: {strength}
Tradeoff: {tradeoff}

请选择 A、B 或 C。也可以说明希望融合哪些元素；融合方案会先再出一张确认稿，确认后才进入整套设计与 PPTX 制作。
```

Stop after this request. Do not generate remaining slides, isolated assets, or PPTX code before explicit approval.

## 4. Chosen-direction full-page slide

Use this only after the user has explicitly approved one direction.

```text
Use case: productivity-visual
Asset type: one complete 16:9 enterprise presentation slide design draft

Task:
根据已确认的设计方向，为整套演示文稿设计第 {slide_number} 页高保真 PPT 页面。

Locked content:
- Slide purpose: {purpose}
- Exact title: "{title}"
- Exact subtitle: "{subtitle_or_none}"
- Exact content and labels: {exact_copy}
- Required relationships: {information_structure}

Approved visual system:
- Selected direction: {selected_direction}
- Palette: {palette}
- Typography: {typography}
- Grid and spacing: {grid}
- Icon and graphic language: {icon_style}
- Density: {density}
- Rejected elements: {rejected_elements_or_none}

Create one complete presentation page with a silhouette appropriate to this page type. Preserve the approved visual DNA without repeating the same card-grid composition on every page. Keep the design feasible to reconstruct with native PowerPoint objects and isolated PNG assets.

Do not add claims, labels, logos, interface chrome, mockup scenes, watermarks, or decorative text. Output one complete landscape slide image only.
```

## 5. One icon or symbolic graphic

Generate one icon per call.

```text
Use case: logo-brand
Asset type: isolated icon for direct placement in a PowerPoint slide

Task:
重新设计一个独立的 {icon_subject} 图标，用于已确认风格的企业 PPT。

Approved style:
- Colors: {colors}
- Stroke or fill: {stroke_or_fill}
- Corner and geometry character: {geometry}
- Depth and finish: {finish}

Composition:
- One centered icon only, with generous padding.
- Front-facing clean silhouette and crisp antialiased edges.
- No text, letters, numbers, label, badge copy, watermark, or extra objects.

Background-removal constraint:
Create the icon on a perfectly flat solid {key_color} chroma-key background.
The background must have no gradient, texture, floor, reflection, or lighting variation.
Do not use {key_color} anywhere in the icon.
```

Use `#00ff00` unless the icon contains green; then use `#ff00ff`. Remove the key locally and validate the alpha result.

## 6. Complex decorative element

```text
Use case: stylized-concept
Asset type: isolated decorative element for a PowerPoint slide

Task:
Recreate only this decorative element: {element_description}.

Approved visual system:
- Palette: {palette}
- Material or texture: {material}
- Line weight and roundness: {style_details}
- Intended placement and size: {placement}

Constraints:
- Isolate one element only.
- Preserve the approved direction's perspective and finish.
- No text, numbers, unrequested icons, border frame, watermark, or background scene.
- Keep the complete element inside the canvas with generous padding.
- Use a perfectly flat {key_color} chroma-key background for local alpha extraction.
```

## 7. Targeted revision

Use a single-change revision instead of rewriting the whole design prompt:

```text
Keep the current slide's exact content, business relationships, approved visual system, and all unaffected elements unchanged.
Change only: {one_specific_change}.
Do not add or remove any other content.
```

## Prompt-sidecar rule

Save the final prompt that produced every option, selected draft, and generated asset:

```text
Provider: {imagegen_or_zenmux}
Model: {model_if_known}
Operation: {generate_or_edit}
Reference images sent externally: {none_or_paths}
Prompt: {final_prompt}
Output: {saved_path}
```

Never record API keys or authorization headers.
