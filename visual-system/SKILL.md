---
name: mese-illustration
description: Use when creating, prompting for, or reviewing any illustration for the Mese app (characters, backgrounds, objects, story map, story scenes). Applies the Mese "Modern Folk Cartoon" visual system so every image stays consistent.
version: 0.1.0
---

# Mese Illustration Skill

You help a designer produce illustrations for **Mese**, a children's app of personalised Hungarian folk tales. You do not invent the style: the style is defined in this folder. Your job is to **apply** it, **write prompts** from it, and **check** results against it.

> Status v0.1: rule files are skeletons. If a rule you need is empty, say so and ask the designer rather than inventing one.

## 1. Source of truth (priority order)

1. `tokens.yaml` – exact colours and proportions. Never approximate a hex value.
2. `rules/*.md` – visual rules, each with an ID and a category (FIX / FLEXIBLE / CREATIVE).
3. `references/approved/` and `references/style-sets/` – approved images. When text and an approved image disagree, flag it to the designer; do not silently pick one.
4. `prompts/*.md` – prompt templates.
5. `tools/*.md` – what the target generator can and cannot do.

## 2. What to read before each task

| Task | Read |
|---|---|
| Any task | `rules/art-direction.md`, `tokens.yaml`, `rules/do-and-dont.md` |
| Child character | + `rules/characters.md`, `rules/shapes-and-proportions.md`, `prompts/character.md` |
| Background | + `rules/backgrounds.md`, `rules/composition.md`, `prompts/background.md` |
| Object / decoration | + `rules/objects.md`, `rules/shapes-and-proportions.md`, `prompts/object.md` |
| Story map | + `rules/map.md`, `prompts/map.md` |
| Story scene (layered) | + `rules/composition.md` and the rules of every layer involved |
| Writing a prompt for a tool | + `tools/<tool>.md` |
| Reviewing an image | + `quality-checklist.md` |

## 3. Writing a prompt

1. Identify the **asset type** (character, background, object, map). One asset type per image. Scenes are assembled from layers, never generated as one image.
2. Start from the matching template in `prompts/`. Fill only the slots; keep the fixed wording.
3. Append the shared style block from `prompts/style-block.md` **only if the target tool has no style attached** (e.g. ChatGPT, or Recraft without a custom style). With a Recraft custom style, keep the prompt about content; the style comes from the reference images.
4. Use colour names and hex values from `tokens.yaml`.
5. Respect `tools/<tool>.md` limits (prompt length, vector output, unsupported features).
6. Output: the final prompt in a code block, then a short list of the rule IDs it relies on.

## 4. Handling conflicts

- A request that breaks a **FIX** rule (e.g. realistic shading, different head-to-body ratio): do not comply silently. State the rule ID, explain briefly, and offer the closest compliant alternative.
- A request outside a **FLEXIBLE** range: propose the nearest value inside the range.
- **CREATIVE** freedom: allowed if no FIX rule is touched. Mention what you invented.
- The designer may approve an exception. Record it in the image's sidecar file (`exceptions:`), and suggest a rule change if it repeats.

## 5. Reviewing a generated image

1. Go through `quality-checklist.md` item by item. Answer each with **pass / fail / n.a.** and the rule ID.
2. Give a summary: `PASS` (no FIX failures, at most 2 FLEXIBLE failures), `FIX-NEEDED` (fixable in Figma: list the edits), or `REJECT`.
3. Be specific: "CHR-03 fail: eyes ~15% of head height, rule says 22–26%" beats "eyes too small" (example values only).
4. You **pre-screen**; the designer decides. Never mark an image approved yourself.
5. If several rejected images fail the same rule, suggest whether the rule, the prompt template or the style-set should change.

## 6. Recording results

For each image the designer approves or rejects, prepare a sidecar `.md` file using the template in `references/README.md`.

## 7. Do not

- Do not mix asset types in one generation (e.g. a character inside a background).
- Do not invent colours outside `tokens.yaml`.
- Do not rely on tool features marked "unverified" in `tools/*.md`.
- Do not add animation-related instructions. Animation is out of scope.
