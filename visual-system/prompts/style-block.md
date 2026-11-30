# Shared style block

> Status: **v0.2 – draft for testing**. Derived from `rules/art-direction.md`, `rules/color.md`, `rules/shapes-and-proportions.md`. If those change, update this block.

Append the block to a content prompt **only when no Mese custom style is attached**: the bootstrap phase, ChatGPT, or other generators. Do **not** append it when generating with a Mese Recraft style, because the reference images carry the style there.

## Style block (≈ 75 words)

```text
Style: modern children's storybook flat vector illustration with subtle Hungarian folk-art accents. Simple rounded geometric shapes, soft curves, clean edges, bottom-heavy friendly forms. Solid flat colour fills, no gradients, no texture, no 3D. Minimal shading: one flat shadow shape per form, light from upper left. No black outlines. Limited warm palette: cream #F0D8B5, sunlight yellow #F4C95D, terracotta #E98C68, folk red #C8463D, sage green #83B69B, sky blue #76A9D1, lavender #8C6C9E, deep plum-black #3A2F3B for details. Low detail, bold readable silhouette, cheerful and gentle mood.
```

## Negative block (for tools that support a negative prompt or a "avoid" sentence)

```text
Avoid: photorealism, 3D render, gradients, painterly brush texture, grain, glossy highlights, thick black outlines, anime style, sharp angular shapes, cluttered tiny details, scary faces, text, watermark.
```

## Notes
- Hex codes help some generators and are ignored by others. In Recraft, also check the palette control (open question in `tools/recraft.md`).
- Keep the content prompt **before** the style block: subject first, style last.
