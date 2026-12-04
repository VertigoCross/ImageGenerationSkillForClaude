# What the game does to a wish

Rebuilt from captured in-game regenerations (app 1.1.86, still true in 1.1.99). Most test images in this skill's map were direct renders; this file holds what changes when a wish goes through the real game.

## The chain
1. **Base prompt.** The game's writer model (Gemma) writes 1,500-2,400 characters from the hero's bio and backstory. Its template requires "photorealistic", "editorial-quality full-body photograph", "35mm", a realistic human appearance, "fully clothed", "no on-image text, logos", positive phrasing only, and a background location the app picks.
2. **Wish merge.** The writer rewrites the base with the wish as top priority, but keeps "photorealistic", the hero's identity and build, and the base scene and brightness unless the wish replaces them. "No X" lines get rewritten positively or dropped.
3. **Anime hero flag.** Deletes the word "photorealistic" and prefixes "Anime illustration style, Male/Female." Every other photo word stays.
4. **Render.** The image model at medium quality, text to image.

## Consequences
- The wish fights a photo prompt. The realism pull comes from the game, not the image model. Put the anti-realism clause early: リアルさなし、3Dなし、写真ではない (drawn looks only).
- The base scene (often a wet neon street) survives unless the wish names a concrete replacement scene. Give dry ground, a light direction and a contact shadow, or the hero floats.
- Rendering-only words get smoothed away. Concrete facts about bodies, objects, ground and light survive almost word for word.
- Studio names collapse to one mention; the rewriter also adds photographic polish (mist, bloom, "editorial photograph feel").
- Short "no X" lists are rewritten or lost. Describe the positive replacement.

## Rules that matter most in-game
- **Whole-image line.** "Whole image, character and background, in one <style>: same outlines, flat fills" (画面全体（彼女と背景）を一枚の〜). Without it the hero looks pasted onto a backdrop.
- **Object and format styles land on every hero** (sticker, badge, PVC figure, capsule toy, felt, acrylic stand, gacha card): they bring their own plain backdrop. Styles drawn INTO the original scene keep a photo background.
- **Photo-leaning heroes** (small real animals such as Newt) stay photographic under overlays unless the wish says to redraw the whole image and names a background: 写真ではなく、実写ではなく、この画風で画面全体を描き直す.
- **Body-plan line for non-humanoids:** キャラクターの種族と体の形（足の数、四つ足か二本足か）はそのまま変えず、服や持ち物を増やさない.
- **Anchor line keeps the hero** when the style is strong: restate 2-3 signature anchors at the end.
- **Strict palette locks win through the rewriter** (unlike direct renders, where the hero's colours beat the style palette).
- **Hardware tells work, era names don't** (scanlines, CRT bleed, dither, polygon jaggies vs "1990s").
- **Digitigrade legs and four-fingered hands never landed** through the rewriter. Put them in the backstory, not the wish.
- **Kemonomimi vs anthro must be in the backstory** ("human face, panther ears, tail"), or the model draws a muzzle.
- **Stacking degrades.** Style + effect + pose + costume in one wish makes each half strength. One proven style block + 1-3 short hero lines.
- **Reroll before rewording.** The same wish varies between runs.

## Fashion Week
Fashion Week is an image edit of the hero's main image: face, hair and pose come from that image; the wish changes outfit, scene and feet. Set the main image to the look you want kept first.
