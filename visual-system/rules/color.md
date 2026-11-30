# Colour

> Status: **v0.2 – draft for designer review**. Rule ID prefix: `COL`.
> Exact values live in `tokens.yaml`. This file explains **how** to use them.

## Scope
Palette structure, colour roles, ratios, contrast, skin and hair colours, and moods.

## Palette structure
- **8 hues** (the original 7 + **Folk red**, added to carry the folk-embroidery identity).
- Each hue has **3 steps**: `light`, `base`, `dark`.
- **3 neutrals**: `paper` (lightest), `cream`, `ink` (darkest, replaces black).
- **Skin** and **hair** sets for characters.

Ramp rule (how the steps were derived, for adding future hues):
- `light` = base mixed 55 % toward `paper`.
- `dark` = base mixed 45 % toward `ink`.

Warm mixing keeps every step in the same family.

### Why the additions
| Addition | Reason |
|---|---|
| `ink` #3A2F3B | The palette had no dark anchor. Outlines, eyes and deepest shadows need one. A warm plum-black, never pure black. |
| `paper` #FBF3E6 | A lightest background tone lighter than cream, for skies and UI-adjacent areas. |
| `folk_red` #C8463D | Hungarian folk art is built on a strong red. Raspberry alone is too soft to carry tulips and embroidery. |
| `dark` steps | The base colours are all mid-tones (luminance 0.31–0.41). Without darker steps, shapes merge and silhouettes fail. |

## FIX – must not change
- **COL-01 Palette only.** Use only `tokens.yaml` values. No other hues, no opacity tricks that create new colours (except `COL-12`).
- **COL-02 No pure black or pure white.** Use `ink` and `paper`.
- **COL-03 Shadows use the `dark` step of the same hue**, never grey or black over the colour.
- **COL-04 Value contrast for silhouettes.** A character or object must differ from the background behind it by at least one ramp step in lightness (e.g. a `base` figure on a `light` background). Rule of thumb: **light background, mid-tone subject, dark details.**
- **COL-05 Eyes and the darkest details** (pupils, brows, mouth line) are `ink`.

## FLEXIBLE – may vary within limits
- **COL-10 60 / 30 / 10 ratio per image.**
  - ~60 % dominant: neutrals plus one nature hue.
  - ~30 % secondary: 1–2 hues.
  - ≤ 10 % accent: `folk_red` or `sunlight`.
- **COL-11 Max 5 hues per asset** (neutrals not counted). Objects: max 3.
- **COL-12 Atmospheric depth:** far background planes may use the `light` steps only. This is the only allowed way to show distance.
- **COL-13 Folk ornament colours:** `folk_red`, `sunlight`, `sage`, `sky_blue` on `cream` or `paper` ground. One ornament uses at most 3 hues.

## Moods (FLEXIBLE, one per scene)
| ID | Mood | Dominant | Accent | Notes |
|---|---|---|---|---|
| COL-30 | Day (default) | paper, sky_blue.light, sage | sunlight, folk_red | |
| COL-31 | Dusk | terracotta.light, raspberry.light, lavender | sunlight | warm sky, longer shadows |
| COL-32 | Night | sky_blue.dark, lavender.dark, forest.dark | sunlight (moon, windows) | no pure black; stars as small sunlight dots |
| COL-33 | Magic | lavender, raspberry.light | sunlight sparkles | for enchanted places and objects only |

## Skin and hair (characters)
- **COL-40** Skin uses one tone from `skin` in `tokens.yaml`, with its paired shadow. Cheeks: a `raspberry.light` circle.
- **COL-41** Hair uses one tone from `hair`. The hair shadow is the paired `dark`.
- In v1, the boy and girl have **default** skin and hair, set in `tokens.yaml`. Other values are prepared for later customisation.

## CREATIVE
- Choosing which of the 8 hues lead a given tale, within the 60/30/10 ratio and the mood table.

## Reference images
Palette preview: `../references/palette-preview.png`.
