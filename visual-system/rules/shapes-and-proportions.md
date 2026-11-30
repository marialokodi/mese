# Shapes and proportions

> Status: **v0.2 – draft for designer review**. Rule ID prefix: `SHP`.
> Character-specific proportions are detailed in `rules/characters.md`. This file holds the shared system.

## Scope
Shape language, corners, outlines, level of detail, vector cleanliness, and the shared scale system that lets layers fit together.

## FIX – must not change

### Shape language
- **SHP-01 Base shapes:** circle, oval, rounded rectangle, rounded triangle, soft "bean" curves. Complex forms are combinations of these.
- **SHP-02 Corners are rounded.** Corner radius ≈ **15–25 % of the shorter side** of the shape. Tiny accents (leaf tips, pine zigzags) may be pointed but never sharp-thin.
- **SHP-03 Bottom-heavy, stable forms.** Houses, trees, castles and characters are wider or heavier at the bottom: friendly and grounded.
- **SHP-04 Gentle irregularity.** Slightly hand-drawn proportions (a roof a little crooked, a tower a little bulgy) are welcome. Wobbly or sketchy *lines* are not; edges stay clean vectors.

### Detail and vector cleanliness
- **SHP-05 Detail budget** (approximate, filled shapes):

  | Asset | Max shapes |
  |---|---|
  | object | ~40 |
  | character | ~80 |
  | background plane | ~150 |

  If it needs more, it is too detailed.
- **SHP-06 Minimum feature size:** no shape smaller than **1 % of the asset's height**. Smaller details disappear and create messy SVG paths.
- **SHP-07 No stroke-only drawings.** Everything is filled shapes; strokes only for tonal outlines (`SHP-10`) and folk "stitch" lines.
- **SHP-08 Clean SVG:** closed paths, no stray fragments, no overlapping duplicate shapes, flat fills only. These are checked after generation and fixed in Figma.

### Outline
- **SHP-10 Outline style (when used):** tonal. The outline is the `dark` step of the fill colour, or `ink` for faces. Uniform width ≈ **1–1.5 % of asset height**, round joins and caps. One width per asset. No black outlines, and no varying "brush" width.

## Shared scale system (FIX)
Everything is measured in **C = height of the child character** (≈ 3 heads tall, see `CHR`). This keeps layered scenes consistent (`CMP`).

| Element | Height in C |
|---|---|
| Child | 1 C |
| Adult (later) | ~1.6 C |
| House door | 1.4 C |
| One-storey house (to ridge) | 2.5–3 C |
| Castle gate | 2 C |
| Castle (whole) | 6–10 C |
| Fence | 0.6 C |
| Mushroom / flower | 0.15–0.4 C |
| Hand-held object (apple, key) | 0.08–0.15 C |
| Tree (foreground) | 3–5 C |

- **SHP-20** New elements get a C value here before production.

## FLEXIBLE
- **SHP-30** Exaggeration: magical or "important" objects may be up to 1.5× their table size (e.g. a giant golden apple).
- **SHP-31** Outline: on or off per asset type, but consistent within a type. The decision is made in step 3 testing and recorded here.

## CREATIVE
- Unusual silhouettes for magical things (twisting towers, round doors), as long as they are built from SHP-01 shapes.

## Reference images
None yet (step 3).
