# Taleborn image wish skill (beta)

A Claude skill that writes Taleborn image wishes: the 500-character text box that redraws your hero. Tell Claude the look you want (a style, a camera shot, a game screen, a piece of art to match) and it hands back one ready-to-paste wish in Japanese, with its character count and what to expect.

It is built from about 1,600 test images, each compared with its exact prompt to see which words actually change the picture.

**See the rules with pictures:** [Taleborn wish rules gallery](https://claude.ai/artifact/BFsGPTM9Bua7NdoFJkQkAA). Each rule has a before/after pair or examples, the exact prompt, and a Copy button.

## Install
1. Download **taleborn-image-wish.zip** from the [latest release](https://github.com/VertigoCross/ImageGenerationSkillForClaude/releases/latest) (under Assets). Don't use the green Code > Download ZIP button or the "Source code" zips: Claude won't accept them.
2. In Claude, go to **Settings > Capabilities > Skills**, upload `taleborn-image-wish.zip` as it is (no need to unzip it), and switch the skill on.
3. Start a chat and say something like "write me a Taleborn image wish for a 90s cel anime look". Paste your hero's bio first so Claude can build your hero block.

Full walkthrough: [`taleborn-image-wish/GETTING-STARTED.md`](taleborn-image-wish/GETTING-STARTED.md).

## What's inside
```
taleborn-image-wish/
  SKILL.md                      instructions Claude follows
  GETTING-STARTED.md            how to use it
  references/
    rules.md                    every tested rule, with wording to use and avoid
    style-library.md            short proven style lines + index
    styles/                     ~680 test prompts that landed, by family and genre
    character-blocks.md         writing a hero block, cropped blocks, examples
    wish-templates.md           wish skeleton, worked example, pre-flight checklist
    in-game-pipeline.md         what the game does to a wish before drawing it
```

## The five things that matter most
1. Describe how the picture is made (ink, dither, felt, flat polygons), not what it's called.
2. Put the style on the hero too, part by part for 3D and craft looks.
3. Restyle the outfit into the look while keeping the hero's signature features.
4. Name colours, never counts.
5. Anything you describe gets drawn, so leave out what shouldn't be seen.

## Beta notes
- Most tests were direct renders on the same image model the game uses; a smaller set went through a rebuilt copy of the game's prompt chain. In-game results can differ, so reroll once before changing wording.
- The example heroes in the gallery and files are a fixed test cast. Use their wording patterns, not the heroes.
- No famous characters, logos or lookalike layouts: the skill steers away from them on purpose.

Feedback and failed wishes are welcome: paste the wish and describe what came out.
