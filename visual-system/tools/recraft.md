# Recraft – tool notes

> Last checked: **2026-11-30**. Recraft changes often. Re-check this page against the Recraft UI and docs before relying on it, and update the date.

## 1. Verified capabilities

Sources: Recraft docs (styles, V4 Styles model, custom-style how-to, MCP reference), as surfaced by search, cross-checked with partner docs (Runware, fal.ai, Picsart, Replicate). recraft.ai could not be fetched directly when this was written.

| Capability | Status |
|---|---|
| **V4 Styles**: a custom style is built from **1–10 reference images** (PNG/JPG/WEBP), with no training step | ✅ verified |
| V4 Styles has **no "style prompt" text field**. The style comes from the images only. | ✅ verified |
| The legacy (V2/V3) custom-style flow still has a style prompt field, plus Mimic / Type / Palette settings | ✅ verified (legacy, **not used** by Mese) |
| **Precise** (default, follows references closely) and **Flexible** (matches the general vibe) modes, **set when the style is created** | ✅ verified in UI 2026-11-30 |
| Custom styles **can be shared with the team** | ✅ verified in UI 2026-11-30 |
| **V4 Styles Vector** model outputs **SVG** with a custom style (a Pro vector variant also exists) | ✅ verified |
| A style is reusable via `style_id` and **must be used with the model it was created with** | ✅ verified |
| Regular **V4.1** models (incl. V4.1 Vector) **do not accept custom styles** | ✅ verified (some sources conflict, see §4) |
| API: `POST /v1/styles` creates a style, optional per-image weights | ✅ verified (API not used by Mese v1) |

**Consequence for Mese:** the style lives in the **reference images**, not in text. Our markdown rules reach Recraft only in two ways: (1) by deciding which images go into a style-set, and (2) through short content prompts written from `prompts/`.

## 2. Mese setup: four styles

| Recraft style name | Built from | Model | Mode |
|---|---|---|---|
| `Mese – Character v1` | `references/style-sets/character/` | V4 Styles Vector | Precise |
| `Mese – Background v1` | `references/style-sets/background/` | V4 Styles Vector | Precise |
| `Mese – Object v1` | `references/style-sets/object/` | V4 Styles Vector | Precise |
| `Mese – Map v1` | `references/style-sets/map/` | V4 Styles Vector | Precise |

- Start with **Precise**. The mode is fixed at creation, so trying **Flexible** means creating a second style from the same set (e.g. `Mese – Background v1 (Flexible)`). Keep the better one and record the decision in `CHANGELOG.md`.
- Share all four styles with the team so everyone generates with the same style versions.
- **Style-set curation rules:**
  - 6–10 images per set.
  - One asset type per set: no characters in background references.
  - The same palette (`tokens.yaml`) across all four sets.
  - Varied **subjects** within a set (so Recraft learns the style, not one object).
  - Clean, simplified vectors exported as PNG at ≥ 1024 px.
- When a style-set changes, create a **new** Recraft style with a bumped version (`v2`). Do not edit or delete the old one while assets made with it are still in use.

## 3. Workflow

### Phase A – bootstrap (no style exists yet)
1. Write prompts from `prompts/<type>.md` + `prompts/style-block.md` (the style block is needed here because there is no custom style yet).
2. Generate with **Recraft V4 Vector** (no custom style) **and** with ChatGPT (see `tools/chatgpt.md`), using the same prompts. 15–30 candidates per asset type.
3. Save results to `references/candidates/`. The AI pre-screens them with `quality-checklist.md`, and the designer picks the best.
4. The designer fixes the picks in Figma, then exports them to `references/style-sets/<type>/`.

### Phase B – production (style exists)
1. Select the Mese style for the asset type and the **V4 Styles Vector** model.
2. Use the content prompt only (no style block). Keep it short and concrete.
3. Generate, run the AI pre-screen, let the designer decide, clean up in Figma, and export the SVG.

## 4. Open questions – check in the Recraft UI

- [ ] Does a style built from PNG references work well with the **Vector** model, or do vector references help?
- [ ] **Prompt length limit** for V4 Styles (secondary source: ~10,000 characters; unconfirmed).
- [ ] Does V4.1 really reject custom styles in the web app? (Some third-party pages disagree.) Mese uses V4 Styles regardless.
- [ ] Is a **colour palette** control available alongside a V4 custom style, and does it help or fight the style?
- [ ] Licence and commercial-use terms of the current plan for generated assets.

When an item is answered, move it to §1 with the date.
