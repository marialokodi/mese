# Art direction

> Status: **v0.2 – decided with the designer**. Rule ID prefix: `ART`.
> Read together with `tokens.yaml` and `rules/color.md`.
> Source tags: **[brief]** = original project brief · **[D]** = designer decision (2026-11-30) · **[test]** = decided after bootstrap testing.

## Scope
The overall Mese look: what the style is, how strongly Hungarian folk art shows, viewpoint, shading, outline and tone. Every other rule file refines this one.

## The style in one sentence
**Modern Folk Cartoon:** a playful, rounded flat-vector world for children aged 3–10, with **strong but modernised Hungarian folk decoration** on everything people made: houses, gates, clothes, objects and frames. Nature stays simple and plain.

## FIX – must not change

### Rendering
- **ART-01 Flat vector.** Solid colour fills only. No gradients, painterly texture, photo texture or 3D look. [brief]
- **ART-02 Simple, rounded geometric shapes** with recognisable silhouettes and a low level of detail. [brief]
- **ART-03 Shading: one flat shadow shape per form**, in a darker shade of the same colour, with **one consistent light direction** across all assets. No highlights, no gradients. [D]
- **ART-04 Palette only.** Colours come from `tokens.yaml` (see `COL`). [brief]

### Viewpoint
- **ART-10 Side view in flat planes.** Backgrounds are built like a stage: foreground, middle ground and background planes placed one behind the other, seen straight from the side. No top-down or strong perspective views, except the story map (`MAP`). [D]

### Folk character
- **ART-20 Strong but modern folk decoration.** Ornament appears regularly. It is simplified, geometric and built from clean shapes, in the Mese palette. The goal is "contemporary design inspired by folk art", not ethnographic reproduction. [D]
- **ART-21 Where ornament goes:** [D]
  - buildings, gates, fences,
  - clothing and objects,
  - frames, borders and UI-adjacent elements.
- **ART-22 No ornament in nature.** Trees, clouds, meadows, water and mountains stay plain shapes without folk patterns. [D]
- **ART-23 Regional patterns allowed.** Recognisable regional styles (e.g. Kalocsa, Matyó, Székely carved gate) may be used, simplified to the Mese shape language and palette. [D]
- **ART-24 No national or political symbols:** no flags, coats of arms, Holy Crown or political symbols. [D]

### Tone
- **ART-30 Mild excitement.** Tales may include a dark forest, a big dragon or a witch, and these may look a little spooky. No frightening faces, no visible fangs or teeth, no blood, no violence, no realistic weapons. [D]

## FLEXIBLE – may vary within limits
- **ART-40 Outline: two candidates, decided by testing.** [D → test]
  - **A – tonal outline:** a thin line in a darker shade of the shape's own colour.
  - **B – thin dark outline:** a uniform thin line in the dark anchor colour (indigo, see `COL`), never black.

  Both are generated in the bootstrap round. The winner becomes FIX and is recorded here.
- **ART-41 Mood:** day (default) or night, one per scene (see `COL`). [D]
- **ART-42 Ornament density:** how much of a building, garment or object carries ornament is free within ART-21/22. The limits are defined per asset type in `CHR`, `BG` and `OBJ`.

## CREATIVE – free, as long as FIX rules hold
- Small storybook details and the design of magical objects and buildings (e.g. a castle spinning on a duck's leg), built from the same shapes, palette and ornament vocabulary.

## Open (decided in later rounds)
- Shape language in detail: corner radii, detail budget, proportions → `rules/shapes-and-proportions.md`.
- Light direction (which side) → `rules/composition.md`.
- Ornament motif vocabulary and per-asset density → `rules/objects.md`, `rules/characters.md`, `rules/backgrounds.md`.

## Reference images
None approved yet (step 3).
