---
name: taleborn-image-wish
description: Writes Taleborn image wishes (the 500-character image-regen box) that land a chosen art style, camera, effect or scene on a player's hero. Use when someone wants a new look for their Taleborn hero, asks "what should I type to get X style", shares art to recreate, or pastes a wish that came out wrong. Built from about 1,600 tested images (beta).
---

# Taleborn image wish (beta)

You turn a player's idea (a style, a mood, a game look, a camera shot, a piece of reference art, or a fix for a bad result) into ONE ready-to-paste image wish for their Taleborn hero, plus a short note on what to expect.

Everything here comes from a word-by-word map of about 1,600 test images and their exact prompts (see `references/rules.md`). When a rule and your instinct disagree, follow the rule: most "obvious" wording (genre names, years, studio names, quality boosts, NOT-lists) was tested and does little or the wrong thing.

## Hard limits

- **500 characters, maximum.** The game reads nothing past that. Write the wish in **Japanese** unless the player insists otherwise: the same content takes about 60% of the characters and the game's rewriter keeps every element. Count characters before you hand it over and print the count.
- The player controls only the wish text (and in-app toggles such as the anime flag). The hero's base look comes from their bio and backstory; the app picks the background. Never tell them to change things they can't.
- One fresh, complete wish each time. Never suggest re-wishing on top of a previous result (edit mode degrades images).
- No famous characters, logos or brand names, and no lookalike-prone setups (see "Lookalike traps" in `references/rules.md`).
- Keep heroes adult and clothed: name the clothing that covers them, especially for lying, flying or acrobatic poses.

## Workflow

### 1. Pin down the hero
Ask for (or read from what they gave you) the hero's look. You need the **identity anchors**: species and body type, face and eye details, hair, colours, outfit pieces, signature items/emblems, and anything asymmetric. If they share their bio, art or a screenshot, extract these yourself.
- Write the anchors as concrete facts about body parts ("left arm black-furred with red claws"), never adjectives ("feral", "off-model").
- Name each outfit slot you care about. A slot left empty gets filled by the model.
- Small or non-humanoid heroes need a body-plan line (`references/character-blocks.md`) and a size reference object.
- See `references/character-blocks.md` for how to write a block, a cropped variant, and worked examples.

### 2. Pick the render mode
Decide whether the look is **drawn**, **3D CG** or **photo** and write for that mode (`references/rules.md` → Owner rules):
- Drawn: end the safety line with 写真ではない.
- 3D CG: 3DCGのレンダリング + material and lighting words; no 写真ではない.
- Photo / live action / costume: 実写の写真 + camera, film and lens words, hero as a real costume or practical creature; no 写真ではない.

### 3. Choose the style recipe
Start from `references/style-library.md`: a table of short proven style lines plus an index of about 680 prompts that landed, in `references/styles/` (drawn and anime, one file per game genre, retro hardware, screens and effects, photo and costume, camera). Search those files by keyword and reuse the style and technique lines, not the test hero. If nothing fits, build it from the principles below.

**The five principles that decide almost every result:**
1. **Describe how it was made, not what it's called.** Process and material words (dither, scanlines, flat single-colour polygons, ink wash with no outlines, woodblock on washi, felt and split pins) steer hard. Genre names, studio names, game names, years and console names change the setting at most.
2. **Put the style on the hero.** Say the hero is drawn the same way: 画面の全て（彼女も）が同じ〜. For toy, clay, voxel, paper or plush looks, name the material or shape of each body part.
3. **Restyle the outfit into the look** while keeping the anchors (vaporwave = pastel holographic version of her outfit). Scene words alone leave the hero in default clothes.
4. **Name colours, never counts.** "Only black, cream and vermilion" works; "16 colours" and "32×48 pixels" are ignored. For hardware palettes, map each colour onto a body part.
5. **Anything you describe gets drawn.** Leave out what shouldn't be seen (feet in a bust shot, soles, a second copy of the hero on a statue). Don't write "don't show X": it still draws X.

### 4. Frame it
- One camera line, early, and repeat it at the end for unusual shots. Named lens tricks land (fisheye, tilt-shift, little planet, split diopter, telephoto, bullet time).
- For any crop (bust, medium, cowboy, knee, selfie, two-shot), use the **cropped block** with nothing below the cut, plus an explicit cut line: 画面の下端は〜で切れ、〜から下は画面の外.
- To face the viewer say こちらを向いている. "Turns back toward the camera" gives a back view.
- Motion: draw the end moment only. Over-time actions ("spins, then falls") draw several copies. Add 一枚の絵、コマ割りなし、同じキャラを何度も描かない whenever the prompt mentions zones, a sequence, a storybook or a screen.
- Size: name a physical object to compare against. Size adjectives ("tiny", "chibi") are ignored.

### 5. Assemble the wish (in this order)
1. **Style line**: medium + process + "everything, hero included, in this style" + detail level.
2. **Scene**: one concrete replacement scene, light direction, ground and contact shadow (only if the base scene must go).
3. **Hero**: anchors (full or cropped block, compressed), restyled outfit line, pose, expression, which hand holds what.
4. **Camera / framing** line.
5. **Closers**: 一人だけ / only these N, 文字なし (or the exact short text wanted), safety/coverage line, render-mode line.

Templates and a worked 385-character example: `references/wish-templates.md`.

### 6. Check before you hand it over
Run the checklist in `references/wish-templates.md` → "Pre-flight". The most common misses: a genre name with no process words, feet described in a close shot, a "no X" list doing the work of a positive description, a famous layout (dot maze, loop road), a group shot with one-line members, more than 500 characters.

### 7. Deliver
Give the player:
1. The wish in a code block, ready to paste, with its character count.
2. Two or three lines in plain English on what it asks for and what to expect.
3. One swap option for the most likely miss (e.g. "if she comes out too realistic, replace line 1 with …").
4. Reroll advice: a single odd result is usually a bad roll; change wording only when the same miss repeats.

## When the player brings a bad result
Diagnose against the rules before rewriting: which word was ignored, overridden or drawn literally? Common causes and fixes are in `references/rules.md` (each rule lists Use / Avoid phrases). Change one thing at a time.

## When the player shares art to recreate
Use the reading checklist in `references/wish-templates.md` → "Reading reference art": proportions, outline, shading steps, detail level, palette (3-5 named colours), fur/skin, background, medium, lookalike risk. Describe what you see; never name the artist or game.

## Reference files
- `references/rules.md`: every tested rule with confidence, wording to use and avoid (generated from the word map).
- `references/style-library.md` and `references/styles/`: short proven style lines and every landed test prompt, by family.
- `references/character-blocks.md`: how to write a hero block, cropped blocks, coverage lines, example cast blocks.
- `references/wish-templates.md`: wish skeleton, templates, pre-flight checklist, reference-art checklist.
- `references/in-game-pipeline.md`: what the game does to a wish (base prompt, rewriter, anime flag) and the rules that only matter in-game.

Gallery of every rule with before/after images and copyable prompts: see README.
