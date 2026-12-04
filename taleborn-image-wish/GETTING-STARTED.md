# Getting started with the Taleborn image wish skill (beta)

This skill helps Claude write the text you type into Taleborn's image wish box, so your hero comes out in the style, pose and shot you want.

## 1. Add the skill
1. Download this folder (`taleborn-image-wish`) as a zip. On GitHub: Code > Download ZIP, then zip just the `taleborn-image-wish` folder if needed.
2. In Claude, open **Settings > Capabilities > Skills** and upload the zip.
3. Make sure the skill is switched on.

## 2. Tell Claude about your hero (once)
Paste your hero's bio, or upload a screenshot or art, and say "this is my hero". Claude will turn it into a **hero block**: a short list of facts about face, hair, body, outfit and signature items. Keep that block and reuse it.

Good things to include:
- Species and body type (human, cat-girl with a human face, anthro rabbit, tiny four-legged newt...).
- Eye colours (which eye if they differ), hair colours from root to tip, marks and scars.
- Every outfit piece you care about, including shoes.
- Weapons and signature items, and which hand holds them.
- Anything different on the left and right side.

## 3. Ask for a look
Some ways to ask:
- "Make my hero look like a 90s cel anime still."
- "A Game Boy screen with my hero as the player sprite."
- "Bust shot, low angle, rain at night, cinematic anime."
- "Recreate the style of this picture" (attach the art).
- "This wish came out too realistic, fix it" (paste the wish and the result).

Claude replies with:
1. One wish in Japanese, ready to paste, with its character count (the game reads at most **500 characters**).
2. A few lines on what it asks for and what to expect.
3. One swap line in case the most likely miss happens.

Japanese is on purpose: the same instructions fit in about 60% of the space, and the game's rewriter keeps them. You don't need to read it.

## 4. Paste and generate
Paste the wish into the image wish box and generate. If one result is odd, **reroll first**: the same wish varies between runs. Change the wording only if the same miss repeats. Always paste a fresh full wish; don't re-wish on top of a result.

## Tips that save the most rerolls
- **Describe how it's made, not what it's called.** "Thick black ink, flat colour, two-step shadows" works; "90s anime" or a studio name barely does.
- **Anything you describe gets drawn.** Asking for a bust shot? Leave the shoes out of the description, or they show up anyway.
- **Name colours, not counts.** "Only black, cream and red" works; "16 colours" doesn't.
- **One moment, one picture.** "Spins, then falls" draws two copies of your hero.
- **No famous characters, logos or layouts.** They pull the picture toward the famous thing.

## What's in the folder
- `SKILL.md`: the instructions Claude follows.
- `references/rules.md`: every tested rule, with wording to use and avoid.
- `references/style-library.md` and `references/styles/`: proven style lines and about 680 prompts that landed.
- `references/character-blocks.md`: how hero blocks and cropped blocks work, with examples.
- `references/wish-templates.md`: the wish skeleton, a worked example and a pre-flight checklist.
- `references/in-game-pipeline.md`: what the game does to your wish before drawing it.

This is a beta. It comes from about 1,600 test images, mostly rendered directly rather than inside the game, so in-game results can differ a little.
