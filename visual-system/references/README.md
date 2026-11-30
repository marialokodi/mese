# References

Images are the part of the system that image generators actually "read". Keep this folder curated.

## Lifecycle

```
candidates/  →  approved/   →  style-sets/<type>/   (best approved images feed Recraft styles)
             ↘  rejected/       (kept on purpose: shows what to avoid)
```

- `candidates/` – fresh generations awaiting review. Can be cleared periodically.
- `approved/` – designer-approved final assets (SVG + PNG preview) with sidecar `.md`.
- `rejected/` – instructive failures with sidecar `.md` (which rule failed). Keep a few per rule, not all.
- `style-sets/{character,background,object,map}/` – 6–10 PNGs per set used to build the Recraft style. Changing a set = new style version.

## File naming

`<type>-<subject>-<nn>.<ext>` e.g. `char-girl-front-01.svg`, `bg-forest-02.svg`, `obj-tulip-chest-01.svg`, `map-village-01.svg`
Prefixes: `char`, `bg`, `obj`, `map`.

## Sidecar template

Every image in `approved/`, `rejected/` and `style-sets/` gets a `.md` file with the same base name:

```markdown
---
file: char-girl-front-01.svg
type: character            # character | background | object | map
status: approved           # candidate | approved | rejected | style-set
system_version: 0.1.0
style: "Mese – Character v1"   # or "none (bootstrap)"
tool: Recraft V4 Styles Vector # tool + model
date: 2026-11-30
rules_shown: [CHR-01, SHP-02]  # rules this image is a good example of
rules_failed: []               # for rejected images
exceptions: []                 # designer-approved deviations
edited_in_figma: true
---
Prompt:
<the exact prompt used>

Notes:
<what is good / what was fixed>
```
