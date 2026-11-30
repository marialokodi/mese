# Art direction

> Status: **v0.2 – draft for designer review**. Rule ID prefix: `ART`.
> Read together with `tokens.yaml`, `rules/color.md`, `rules/shapes-and-proportions.md`.

## Scope
The overall look of Mese: what the style is, what it is not, and how much Hungarian folk character it carries. Every other rule file refines this one.

## The style in one sentence
**Modern Folk Cartoon:** friendly, rounded flat-vector illustration for children aged 3–10. It uses warm folk-art colours and a few small Hungarian folk details (tulips, embroidery borders, carved gables), and it reads at a glance even at small size.

## Pillars
1. **Simple:** few shapes, clear silhouettes, flat fills.
2. **Warm:** a soft, sunny, safe mood; even "danger" in a tale looks mild and storybook-like.
3. **Folk, lightly:** Hungarian identity shows in details and colour, never in costume-museum accuracy.
4. **Consistent:** same shape language, palette and light in every asset, so layers combine into one scene.

## FIX – must not change
- **ART-01 Flat vector rendering.** Solid colour fills only. No gradients, no painterly brush texture, no photo texture, no 3D render look.
- **ART-02 Rounded geometric shape language.** Forms are built from circles, ovals, rounded rectangles and soft curves (details in `SHP`). No sharp, jagged or angular "edgy" forms, except small intentional accents (e.g. a pine tree's zigzag).
- **ART-03 Limited palette.** Only colours from `tokens.yaml` (see `COL`).
- **ART-04 Minimal shading.** At most one flat shadow shape per form, in the colour's `dark` step, plus an optional flat highlight. Light comes from the **upper left** (see `CMP`).
- **ART-05 Low detail, readable silhouette.** Every asset must be recognisable as a solid dark silhouette at 64 px tall.
- **ART-06 Friendly tone.** No horror, gore, realistic weapons, or frightening faces. Villains (e.g. a dragon or a witch) are mischievous or grumpy, not scary.
- **ART-07 Contemporary, international readability.** Folk elements are decorative accents. The result should feel like a modern children's book, not a historical illustration or a souvenir.
- **ART-08 One asset type per image.** Characters, backgrounds, objects and map are produced separately (see `CMP`).

## FLEXIBLE – may vary within limits
- **ART-20 Amount of folk ornament:** 0–2 ornamented areas per asset (e.g. an embroidered collar, a painted gable). Backgrounds: ornament only on man-made elements (gates, houses, fences), never on nature.
- **ART-21 Mood per tale:** day palette (default) or one of the defined moods in `COL-30…` (dusk, night, magic). One mood per scene.
- **ART-22 Outline:** none (default) or a tonal outline (see `SHP-10`). Never black.

## CREATIVE – free, as long as FIX rules hold
- Small storybook surprises: a bird on a roof, a mushroom with a door, a tulip-shaped cloud.
- The invented design of magical objects and buildings (e.g. a castle turning on a duck leg), as long as they follow the shape language and palette.

## Folk motif vocabulary
Use **inspired-by** motifs, simplified to 3–8 shapes each:
- tulip (the signature motif), carnation, simple rose, heart, leaf sprig, bird (small, stylised), sun with rounded rays, scalloped and dotted borders, zigzag "stitch" lines.

Avoid:
- Copying a recognisable regional pattern 1:1 (e.g. a full Kalocsa or Matyó embroidery). Take inspiration only.
- National symbols: flags, coat of arms, Holy Crown, political symbols.
- Stereotyped "peasant" caricature.

## Reference images
None approved yet. They are added in step 3 (`references/style-sets/`).
