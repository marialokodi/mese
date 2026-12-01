# Colour

> Status: **v0.2 – palette approved by the designer (2026-12-01)**. Rule ID prefix: `COL`.
> Exact values live in `tokens.yaml`. This file explains **how** to use them.
> Source tags: **[D]** = designer decision · **[brief]** = original brief · **[proposal]** = not yet decided, open for review.

## Scope
Palette structure, shades, ratios, skin, and day/night moods.

## Palette structure
Origin: candidate "A – Kalocsai", with a lighter canvas and a separate night sky. [D]

| Group | Colours |
|---|---|
| Neutrals | **canvas** (Vászon), **indigo** (Indigó), **night_sky** (Éjszakai ég) |
| 6 main hues, each light / base / dark | **folk_red** (Pipacs), **rose** (Rózsa), **sun_yellow** (Napsárga), **green** (Zöld), **blue** (Kék), **earth** (Föld) |
| Skin | 4 tones with paired shadows. v1 uses `skin_2` only. |

Shade formula (use it for any future hue):
- `light` = base mixed **55 % toward canvas**,
- `dark` = base mixed **40 % toward indigo**.

Preview: `../references/palette-preview.png`.

## FIX – must not change
- **COL-01 Palette only.** Every colour in an asset comes from `tokens.yaml`. No other hues, and no transparency that creates new colours. [brief][D]
- **COL-02 No black.** The darkest colour is `indigo`. [D]
- **COL-03 Indigo is the dark anchor:** eyes, the darkest facial details, and the outline if outline variant B wins the test (`ART-40`). [D]
- **COL-04 Canvas is the base.** Illustrations sit on, and are built around, the warm `canvas` colour. Pure white is not used. [D]
- **COL-05 Shadows use the `dark` shade of the same hue** (one flat shape per form, `ART-03`). Skin shadows use the paired skin `shadow` value. [D]
- **COL-06 Three shades per hue.** Only `light`, `base` and `dark` exist. No in-between values. [D]
- **COL-07 Colour count:**
  - at most **5 main hues per image**,
  - at most **3 per object**.

  `canvas`, `indigo` and `night_sky` are not counted. [D]

## FLEXIBLE – may vary within limits
- **COL-10 60 / 30 / 10 ratio** per image:
  - ~60 % dominant,
  - ~30 % secondary,
  - ≤ 10 % accent.

  Which hues fill each role may change from tale to tale. [D]
- **COL-11 Mood:** `day` (default) or `night`, one per scene. [D]
  - **Day:** `canvas`-based sky.
  - **Night:** `night_sky` sky. Lit elements (windows, moon, stars) use `sun_yellow`. Indigo stays reserved for details, so the night is a little lighter than the deepest dark.
- **COL-12 Skin:** all four tones exist in the palette. **v1 uses `skin_2` for both the boy and the girl.** Other tones are reserved for later customisation. [D]

## CREATIVE
- Choosing which hues lead a given tale, within COL-07 and COL-10.

## Open – proposals to decide in later rounds
These are **not rules yet**. They are recorded so they are not forgotten.
- **[proposal]** Typical roles:
  - `folk_red`: ornament, tulips, roofs,
  - `green`: nature,
  - `blue`: water, gates, clothing,
  - `earth`: wood, walls, trunks,
  - `rose`: flowers, cheeks,
  - `sun_yellow`: light, sun, gold.
- **[proposal]** Far background planes use `light` shades only, to suggest distance in the side-view plane system (`ART-10`). Belongs to the composition round.
- **[proposal]** Cheeks: a small `rose.light` circle. Belongs to the character round.
- **Open:** hair colours for the v1 boy and girl (character round).
- **Open:** which colours ornaments may use, and how many (ornament round).
- **Not checked yet:** how the palette holds up for colour-blind viewers (e.g. red/green). This should be checked before the colour rules are frozen.

## Reference images
- `../references/palette-preview.png`: approved palette with day and night test scenes. The scenes are schematic, not style references.
