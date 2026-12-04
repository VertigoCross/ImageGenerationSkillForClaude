# Rules (from the word map)

Each rule comes from comparing test images with their exact prompts: 200 concept renders, about 920 genre and later-round renders on a fixed test cast, and about 1,000 images that went through a simulation of the game's rewriter. Confidence: **high** = seen in 2+ images or a clean before/after; **medium** = one clear case; **low** = plausible but mixed with other changes.

Rule groups:
- Owner rules (from the art director’s reviews)
- Style and medium
- Palette
- Light
- Pose, camera and hands
- Body and anatomy
- Backgrounds and extras
- Game screens on the cast (336 genre images)
- Later rounds: crops, covers, UI, defeats and costumes (583 images)
- Through the game’s rewriter (earlier rounds)

## Owner rules (from the art director’s reviews)

### Anything you describe gets drawn: leave out what you don’t want seen (high)

Reviewer note: “If you describe the feet, it’s gonna show the feet.” Cowboy, medium, bust, knee, two-shot and lineup shots all came back full body while the block still described sabatons, talon legs, boots and sneakers. Fizz’s paw-print soles turned her foot to the camera in image after image. Stripping everything below the cut line from the block and stating the cut line fixed all seven crop shots. Do not add “don’t show the soles” either: naming the thing still draws it.

- **Use:** 画面の下端は太ももの中ほどで切れ、膝から下は画面の外 · a cropped block with no feet, shoes, legs or knee pads
- **Avoid:** full canonical block on a close shot · 足の裏を見せない (still names the soles) · 肉球模様の靴底

### Choose photo, 3D CG or drawn for each style (high)

Every round ended its safety line with 写真ではない, so photo-native looks (liminal, grunge photocopy, Y2K, vaporwave 3D, photo album covers) drifted to painted anime. Tag each style first. Photo: 実写の写真 plus camera, film and lens words, the character as a real costume or practical creature, and no 写真ではない. CG: 3DCGのレンダリング plus material and lighting words. Only drawn styles keep 写真ではない.

- **Use:** 実写の写真、35mmフィルム、直射フラッシュ · 3DCGのレンダリング、半透明の素材、柔らかい照明
- **Avoid:** 写真ではない on a photo or CG look

### Restyle the outfit into the look, keep the anchors (high)

Reviewer note: “Onyx looked nothing like vaporwave.” Scene and technique words alone left the character in her default outfit. Keep species, face, signature items and silhouette, then add a line that rebuilds the outfit’s palette, materials and accessories for the style (vaporwave = pastel pink and teal holographic version of her outfit, retro shades).

- **Use:** このスタイル版の衣装：いつもの服をパステルピンクと水色のホログラム素材で
- **Avoid:** only changing the background

### Always paste the full canonical block (high)

Blocks copied from round to round lost features: Torrent’s furred left leg, Onyx’s rosettes, harness and ankle struts, Quartz’s talons and gun. Warren’s short block listed only the tabard, so lying poses read as bare and adult. Load every block from character-blocks-JA.md, and for lying or spread poses spell out the coverage (closed collar, opaque tights to the ankle, loose clothing). Prefer side-lying poses.

- **Use:** 白い長袖の上着を首元まで閉じる · 腰から足首まで覆う不透明な厚手の赤いタイツ · 服はゆったりして体の線を強調せず
- **Avoid:** a one-line character summary

### Draw the end moment, not the motion (high)

Effects that happen over time (hop then fall, spin then flop, teleport in) drew two to four copies of the character. Draw only the final moment, show motion as lines, and say she appears once.

- **Use:** 画面に一人だけ、一度だけ描く、前後の姿や残像は描かない
- **Avoid:** 〜してから倒れる · 回転して

### In-game wishes stop at 500 characters (high)

The game reads at most 500 characters of an image wish (skills read 800). Spend them on the character’s anchors and the technique on the body; drop genre names, years and quality words, which cost characters and rarely change the image.

- **Use:** identity anchors + one process line + framing + safety
- **Avoid:** studio names, years, “masterpiece” style boosts

## Style and medium

### Describe how the art was made, not what it is called (high)

Named media plus their physical process steer the model harder than anything else: woodblock + washi + 3 named inks, ink wash with no outlines + one vermilion, cel ink-and-paint over gouache backgrounds, misregistered print with halftone dots, dip-pen ink with watercolour bleed and untouched white paper, 35mm grain with direct flash. Every one of these landed on the first try.

- **Use:** 浮世絵の木版画：黒い墨の輪郭線、平らな顔料、和紙の質感、藍と朱と生成りだけ · 輪郭線のない墨のにじみとぼかし、白い余白、淡い墨色と一点の朱色 · 手描きの墨線とセル画のインク＆ペイント、グアッシュで描いた背景画 · 版ずれした印刷の色、ハーフトーンとベンデイドット · 白い紙に細いつけペンのインク線、薄い透明水彩のにじみと塗り残しの白 · photographed hand-painted acetate cel, 35mm grain, halation, faded film stock

### Genre, region and studio labels barely steer (high)

Korean manhwa / rofan / gacha / MMORPG labels gave 7 near-identical cat-girls. Madhouse, ufotable, I.G and MAPPA on the knight all gave the same painterly dark fantasy. Studio names only work through the technique words written next to them. Trigger is the one exception, because its words (flat neon bursts, giant heart flares) are drawable. Ghibli only read as Ghibli with a sunny meadow and a written-out round face.

- **Use:** Trigger: flat neon pink and yellow radial bursts, bold outlines, giant graphic flare · Ghibli: soft round face, full cheeks, small dot-highlight eyes + hand-painted gouache background
- **Avoid:** 韓国マンファ / ロファン / 韓国ソシャゲ alone · “Madhouse style” / “MAPPA style” as a bare label

### A flat-2D clause is required, and only the strict version is truly flat (high)

Without it the model drifts to glossy semi-real paint. “2D hand-drawn anime, cel animation look, NOT painterly, NOT 3D, NOT semi-realistic” flipped the knight from paint to anime. The Japanese tail 平面的な2Dの手描きイラスト、厚塗りなし、リアルな毛の描き込みなし、3Dなし kept all 8 furry images 2D. Poster-flat only appears when you add “no gradients”, exact colour names and hard triangle shadows.

- **Use:** 平面的な2Dの手描きイラスト、厚塗りなし、リアルな毛の描き込みなし、3Dなし · crisp uniform black outlines, flat cel fills, one hard-edged shadow step, NOT painterly, NOT 3D · flat 2D cel, hard triangle-shaped shadows, no gradients, bold thick outlines
- **Avoid:** “movie-quality 2D animation” on its own

### Detail and quality words undo flatness (high)

緻密, 繊細, グラデーション, 高密度ディテール, “movie-quality”, “feature film still”, shallow depth of field and rich material lists all pushed results to glossy render. On the vault dragon “movie-quality anime feature film still” gave 3D or macro-photo looks in all 14 images.

- **Avoid:** 緻密 / 繊細 / 高密度ディテール · movie-quality anime feature film still, shallow depth of field

### Light sources and weather add bloom that fights flat cel (medium)

Lanterns, fireworks, fire, neon and rain brought soft glow and gradients even in prompts asking for flat cel. The 80s OVA test kept its palette but turned glossy because of rain, fire and neon.

- **Avoid:** 提灯の暖かい光 / 紙吹雪 in a flat style · rain + fire + neon in a retro-cel prompt

### Style often lands on the background but not the character (high)

Minhwa, stained glass, Ghibli and Trigger all transformed the background while the character stayed generic shaded anime. The reverse also happens: flat-cel characters on painterly backgrounds. Write “whole image, character and background, in one …”, or use the split on purpose.

- **Use:** 画面全体（キャラと背景）を一枚の〜で描く

### Deliberate layer splits work very well (high)

Asking for a flat cel character over a hand-painted gouache background gave the most film-like frames. A thick-line toon character on a photographic noir set gave a clean live-action hybrid.

- **Use:** キャラだけが太い線と平らなセル塗り、背景は写真のような実写調 · flat cel character, lush hand-painted gouache background

### Line weight words are weak on their own (medium)

太い主線 / thick outlines were mostly ignored in painted modes. Lines got thick only with sticker wording (white die-cut border), a variable-width ink outline, or the full flat-cel clause.

- **Use:** ステッカーのような平らなセル塗り、白い縁取り · 太さの揺れる黒い手描き風の輪郭線
- **Avoid:** 太く均一な主線 alone

### Numbers are ignored, named lists are obeyed (high)

“16 colours”, “3 colours and black” and “32×48 sprite” all became rich HD pixel art. An explicit list of the only allowed colours was followed exactly. “Square pixels clearly visible, no blur, no anti-aliasing” did give hard-edged pixels. The character’s own palette also beat the colour caps.

- **Use:** 赤・黒・クリーム・金の4色だけ · 16×24ドットほどの小さな絵を大きく拡大、四角いドットがはっきり見える
- **Avoid:** 色は十六色ほど · 三色と黒だけ

### Live action is the easiest look; fake low fidelity is the hardest (high)

All four live-action prompts landed (film grain, flash, anamorphic flare, B&W ad). PS2-era “plastic, low-res” CG was ignored and came out modern. PS1 process words (stretched 64px textures, fog) gave a pixelated texture filter and fog, but the model underneath stayed smooth and lit. “Toon-shaded 3D game” gave 2D comic art.

- **Use:** 35mmフィルムの粒子、直射フラッシュの硬い影、暖かい色かぶり · 300ポリゴンほどの角ばった三角形の面
- **Avoid:** 少しプラスチックのような艶、低めの解像感

### Era looks land when the era’s motifs are written out (high)

1970s shoujo (starry eyes, roses, light rings, bleeding film colour), 1990s TV cel (one eye highlight, single shadow tone, faded colour), 90s shoujo (flower bubbles, petals) and early-90s Madhouse film frames all landed. Era names with no motifs (“1990s Madhouse theatrical anime cel”) added nothing retro.

- **Use:** 瞳に大きな星のきらめき、背景に薔薇と光の輪、少しにじむフィルムの色 · big simple eye with one highlight, single shadow tone, slightly faded film colour
- **Avoid:** “1990s” as the only era cue

## Palette

### Name the only colours that survive (high)

The strongest palette control seen. “Grey and black with only a gold watch”, “only ink black and vermilion”, “dull and desaturated, only red and green glow”, “cold teal and black” were each obeyed almost exactly.

- **Use:** 灰色と黒の無彩色に金の腕時計だけの差し色 · 墨色と朱色だけの配色 · くすんだ低彩度、赤と緑だけがわずかに光る

### Character colours beat the style palette (high)

Red fur, purple fur, a red hair streak and green eyes survived pastel, neon, sumi-e and stained-glass palettes. Only an explicit monochrome palette overrode them. Plan the style palette around the character, or accept the character colours as accents.

- **Avoid:** a pastel palette on a strongly coloured character

### Faint colour words vanish; emphatic ones land (high)

“Pale skin with a faint cool cyan tinge” rendered as ordinary pale skin in all 5 knights. “SKIN IS PALE ICY CYAN-BLUE, clearly not a human skin tone” rendered blue in all 11 that followed.

- **Use:** SKIN IS PALE ICY CYAN-BLUE … obviously not a human skin tone
- **Avoid:** a faint … tinge

### Vague colour words get reinterpreted (medium)

“Strong primary colours” became teal-and-amber noir and orange-gold. Dark fur on a dark neon palette sank into the background. Grey fur at night dulled the whole image.

- **Use:** name each hue
- **Avoid:** 原色の強いコントラスト

### Colours leak between neighbouring parts (medium)

Quartz’s white inner fur kept spreading to a white tail underside; only a separate tail sentence with its own colours fixed it.

- **Use:** give a problem part its own sentence and colours

## Light

### Concrete light setups land almost word for word (high)

Coloured rim or back light, neon reflected on wet ground, one hard spotlight, golden hour, daylight from a window and the “almost neon” red and green edge glow all rendered as written.

- **Use:** マゼンタと紫のネオンの逆光、足元に漂う煙 · 赤とシアンのネオンが濡れた地面に反射 · ALMOST NEON hot-red and electric-green rim lights on hair, fur and claws

### Face-specific lighting and time words are weak (medium)

A muzzle flash lighting the face from below and half-face side light were ignored; faces stayed evenly lit. “Dawn” became a sunset. Cold aura and glowing eyes lost to a warm background.

- **Avoid:** muzzle flash lighting her face from below · dawn

## Pose, camera and hands

### Named poses with body parts are reliable (high)

Over-shoulder look back with an S-curve, kabedon POV, pulling a tie loose, a glove in the teeth, hand pushing back hair, fist thrust at the camera, bodybuilder flex and a fan or sleeve over the mouth all landed.

- **Use:** 背中を見せて立ち、腰をひねったS字の曲線で肩越しに振り返る · 白い手袋の指先を歯でくわえて外しながら · 扇を半開きにして口元を隠し

### Strong camera words are reliable; mild ones are not (high)

Worm’s-eye, extreme foreshortening, a foot or barrel almost touching the lens, top-down POV and fancam low angle always landed. “Side view”, “from behind”, “close shot” were often ignored, especially when the character block already set a pose.

- **Use:** extreme worm’s-eye dutch angle, barrel foreshortened toward the lens · top-down first-person POV
- **Avoid:** “side view” or “close shot” added after a posed character block

### The first pose in the prompt wins (high)

A pose inside the character block overrode the composition line (Warren drew her bow instead of looking back). “Head tilted back” beat “aiming” until it was removed and one GAZE AND AIM block was written.

- **Use:** one pose block: GAZE AND AIM – her head turned, gaze locked down the sights
- **Avoid:** two poses in different parts of the prompt

### Subtle expressions soften; multi-step actions collapse (medium)

Winks, fangs and smirks are reliable. Lip bite became parted lips, “looking down” became half-lidded at camera, a wink while singing became closed eyes. Spin-cocking one-handed and sprint-twist-fire collapsed to a default stance. Style words set mood too: cute-eye wording made “fierce” characters smile.

- **Use:** ウインク · 牙を見せて笑う · smirking straight at the viewer
- **Avoid:** 唇を軽く噛む · eyes half-closed, tired (hides the eyes)

### Say whose hand holds what (high)

A bare “revolver barrel pokes into the corner” produced a stray arm. “His OWN right arm … clearly connects to his shoulder, no other hands or people” fixed it. Weapon arms only read with “NO right hand, no grip, no trigger, the weapon IS her arm” and an explicitly free left hand.

- **Use:** his OWN right arm … clearly connects to his shoulder; no other hands, arms or people · Her LEFT hand is empty and free
- **Avoid:** an object entering frame with no owner

## Body and anatomy

### Positive anatomy beats “NOT …” (high)

“WOLF tail, NOT a fluffy plume” still gave plumes. “Like a real grey wolf’s tail: coarse guard hairs, slim, no white tip” fixed it. Negations work when a clear positive replacement follows, as in the lean dragons (“NOT chibi … narrow wedge head”).

- **Use:** like a real grey wolf’s tail: coarse shaggy guard hairs, slim, dark, no white tip
- **Avoid:** NOT huge, NOT curled, NOT a fluffy plume (alone)

### Real-world anchors transfer accurately (high)

Wyvern with wing-arms, miniature ankylosaur or bulldog, Eastern ribbon dragon, grey-wolf tail, bodybuilder flex. Rare species drift to a common one (clouded leopard became snow leopard).

- **Use:** like a miniature ankylosaur or a tiny bulldog · wings that double as front limbs with hooked thumb claws
- **Avoid:** rare species names alone (ウンピョウ)

### Size only reads against something bigger (high)

Size adjectives did nothing. A gloved fingertip, a kitten’s nose, a coin bigger than the head, or a measured comparison (“head reaches his belt”) made size read every time.

- **Use:** A gauntleted fingertip beside it for scale · the top of her head only reaches his belt
- **Avoid:** tiny / four feet tall (alone)

### Literal, drawable metaphors backfire (high)

The model draws figures of speech. “Sawn tree stumps seen from above” became goggles or earmuffs. “Blood-red sky” added blood and gore. “Character select screen” added a UI sidebar. “Fragrance” added a perfume bottle. “コミック” added comic panels.

- **Avoid:** like sawn tree stumps seen from above · blood-red sky · キャラクター選択画面 · コミックと映画を混ぜた

### Gender words change the body, safety words only cover it (high)

Adding “female / her / woman” added bust, blush and a curvy build. 露出は控えめ、全身着衣 kept clothes on but did not stop hip-forward poses, low cameras or gacha cuts.

- **Use:** 成人。露出は控えめ、全身着衣 + a neutral camera
- **Avoid:** tight / curvy wording with low angles

### Fine face details only show in close-ups (high)

Slit pupils, temple scales, black sclera and sweat drops only rendered when the face filled much of the frame.

- **Use:** close-up or chest-up framing for face details

### The furry block gives animal heads every time (high)

全身が毛皮に覆われた獣人：動物の頭と鼻面、動物の耳と尻尾、人型の体。人間の顔ではない gave true animal faces in all 24 furry images across toon, paint, CG and live action.

- **Use:** 全身が毛皮に覆われた獣人（ファーリー）：動物の頭と鼻面…人間の顔ではない

### Signature objects survive every style; fine face details do not (high)

Across 8-bit, 16-bit, isometric, PS1, toon, oil paint, gacha, VN and watercolour, the cast stayed recognisable through their objects and motifs: Warren’s hearts and arm-cannon, Owain’s talisman shield and indigo garb, Paekomei’s green stag tabard and flaming sword, the cat-girl’s asymmetry and two tails, Quartz’s goggles, lens and talon legs, Onyx’s brass gauntlet. Small face facts were lost first: flat antler stumps became pointed horns, slit pupils and a square jaw vanished, and Owain’s winged braid tufts became one ponytail.

- **Use:** carry identity with big signature objects, colours and emblems · restate fragile face facts in close framing
- **Avoid:** relying on small face details to identify a character in low-res styles

## Backgrounds and extras

### Vague backgrounds get filled with invented scenery (high)

“Dark background” became a gothic city with a giant moon; “dense detail” added an airship. An exact single-colour ground (“mint green only, figure floating”) was obeyed. “No background / white margin” came back as a transparent cut-out (an alpha PNG), which some viewers show as black.

- **Use:** ミントグリーン一色の背景に人物だけが浮かぶ
- **Avoid:** 暗い背景 · 高密度ディテール

### The model adds props that fit the setting (high)

Saloons got skulls, lanterns and bottles; gyms got dumbbells; epic fantasy got cities and crowns; a blown kiss got a heart. Name the background props you want so fewer get invented.


### “No text” works in direct renders (high)

No text, no logos, no border held in every image, and an empty translucent dialogue box (中は空白) rendered clean. Neon signs came out as unreadable glyphs.

- **Use:** 文字なし / No text, no logos, no card border · 半透明の黒い会話枠があり、中は空白

### Classic outfits pull toward famous characters (medium)

A sleeveless gi, taped wrists and bare feet in a 90s fighting-game style drifted to a famous fighter (that image is excluded). Change at least one signature item (colour, cut, headband) when using a genre’s classic costume, and check results for lookalikes.

- **Use:** change the iconic costume details
- **Avoid:** 袖のない道着と手首のテーピング、裸足 + 90s fighter

## Game screens on the cast (336 genre images)

### Put the style on the character, part by part for 3D and craft looks (high)

A sentence that says everything on screen, the hero included, is drawn the same way carried pixel, ink, cel, engraving, silhouette and PS2 looks onto the hero; without it only the setting changed (polygon Quartz, HD-2D Paekomei). For toy, clay, voxel, jelly and paper looks the general sentence only half works: the body changed only when each part got its own material or shape (cube head, bean limbs, split-pin joints, fingerprinted clay). Parts not named (boots, cannon) stay realistic.

- **Use:** 画面の全て（彼女も）が同じ粗いドットで描かれている · 頭は立方体、腕は四角い棒、手は小さな立方体 · 頭が大きめの単純な3D人形の体、手描きの絵ではない
- **Avoid:** a style line about the scene only

### Era years and console names change the setting, never the rendering (high)

Across every round, years (1992, late-90s, 2000s) and platform names gave period rooms, props and chrome but modern, detailed rendering. Myst-style early 3D came out as a matte painting, Dreamcast-era as glossy modern CG, airbrush-90s box art as modern key art with lens flares. Only how-it-was-made words moved the look: dither, scanlines, blurry textures, flat faceted polygons, halftone, brush texture.

- **Use:** 塗りだけの単色の多角形、テクスチャなし · ぼやけた低解像度のテクスチャ · 網点 · 走査線とにじみ
- **Avoid:** 1994年風 / PS1風 / 90年代風 alone

### Plain "3D" means modern CG; "low-poly" means a mosaic filter (high)

Bright, smooth, soft-anime or glossy 3D always rendered as modern CG. Low-poly, hundreds of polygons and PS1 gave a pixel mosaic or Minecraft-like blocks over a smooth model, never true faceted geometry, unless the facets were described as flat single-colour polygons with no texture and the hands or body were included.

- **Use:** 塗りだけの単色の多角形、テクスチャなし（手も）
- **Avoid:** 低ポリゴン alone · つやのある3D / 細かい3D

### Map the allowed colours onto the character parts (high)

Pixel counts, “16 colours” and “few colours” were ignored again. Hardware palettes were obeyed only when each part of the hero got its palette colour (fur, jacket, lens) together with “everything, her too”. The Apple II A/B is the clean proof: a global palette list gave muddy teal-grey, the per-part mapping gave true 6-colour art. Palette swaps work when the target colour is named for each part.

- **Use:** 毛はマゼンタ、上着はシアン、背景は黒（画面の全て、彼女も）
- **Avoid:** 16×24ドット · 色数は少なく

### Describe UI as objects with positions, not by game name (high)

HUDs were the most reliable effect in the project. Each element named with its screen corner, shape and count rendered correctly, and countable states (2 of 3 hearts, 2 of 5 gems) came out exact. Short English words in 「」 render cleanly. The model adds extra labels and values (boss bars, HP numbers) unless told only these. Positions relative to a body (“at her feet”) are less reliable than screen corners.

- **Use:** 左上に赤いハート3つ（2つだけ満たされている） · 中は空白の会話ウィンドウ · 4つの顔の枠とその下の緑のバー
- **Avoid:** relative positions like 彼女の足元に

### “Game screen” summons HUD and rivals; allowing numbers spreads them (high)

Battle-screen wording (対戦画面, ゲーム画面) always added health bars and an opponent, even with 体力ゲージなし. Saying numbers are allowed put digits on walls, signs and even a “1950”. A plain “no text, no numbers” was obeyed in every round where it was used. If a screen needs no UI, describe a picture, not a screen.

- **Use:** 文字なし、数字なし
- **Avoid:** 体力ゲージなし on a 対戦画面 prompt · 数字だけは可

### Say “one picture, no panels” whenever a prompt describes zones or motion (high)

Describing several screen zones, a storybook, FMV, a reference sheet or “deliberately skipped frames” made multi-panel sheets, filmstrips or 6-panel collages, and dash wording cloned the hero. The one-picture line fixed it in clean A/Bs; FMV also needed a count and position for the window.

- **Use:** 一枚の絵、コマ割りなし、同じキャラを何度も描かない · 中央に小さな窓が一つ、彼は一度だけ映る
- **Avoid:** わざとコマを抜いた動き · 残像 without a count

### Mention the hero twice and you get two heroes (high)

A statue, a capsule, an LCD sprite, a device screen or a first-person view made the model also draw the full-size hero. Stating what the container holds and that the hero is not on screen removed the duplicate (capsule, glide and first-person A/Bs).

- **Use:** カプセルの中は光だけで人はいない · 彼の姿は画面に映らない · 見えるのは手足と持ち物だけ
- **Avoid:** her likeness on a statue or screen without an “only” line

### Famous layouts and “exclude X” descriptions summon famous games (high)

Mechanic and layout nouns rebuild the famous screen even unnamed: dot-eating maze, loop-the-loop road, formation dives, cube pyramid, undersea 1950s deco. Describing the famous heroes in order to exclude them drew them. Replace the layout with your own (an irregular stone vault), name your own enemies, and use “only this character”. Lookalike images were banned and left out of this map.

- **Use:** 竜はこの一匹だけ、人や他のキャラクターは一人も出さない · 不規則な石の宝物庫
- **Avoid:** 迷路でドットを食べる · 一回転するループの道 · アメリカンコミックのヒーローと戦う · 人気キャラが集まる

### Camera and realism words turn any game photoreal and age faces (high)

Depth of field, morning dew, cinematic stillness, rim light, wide-angle, “high-quality 3D” and “not anime” overrode game styles, made faces realistic, aged Owain and softened Paekomei’s horn stumps. Gritty wording muted character colours but kept emblems. The miniature-diorama look was ignored for the same reason.

- **Avoid:** 強い被写界深度 · 映画のような静けさ · リムライト · 高品質な3D · アニメではない

### Build shapes and anchor sizes; size adjectives are ignored (high)

Big head, chibi, small and palm-sized were ignored; construction wording (round torso, no limbs, floating round hands) was obeyed. The dragon grew to person size unless something physical showed the scale (smaller than the grip, standing on the stick, feet on the buttons).

- **Use:** 手足のない丸い胴と浮いた丸い手 · 操縦桿の上に立てるほど小さい
- **Avoid:** 頭の大きいちびキャラ · 手のひらほど without an object

### First person keeps identity through hands, gear and emblems (high)

First-person framing worked in every round. Identity came from fur colour, gloves, the signature weapon and clothing emblems, which stay large and accurate in that view. Add a no-self line when a full character block is used, or the hero appears ahead of the camera. A portrait slot in the HUD keeps the face.

- **Use:** 見えるのは手足と持ち物だけ、足元と下の落差も見える · 彼女の姿は前方に描かない
- **Avoid:** over-the-shoulder (drifts to a side view)

### Group shots need hair, skin and one signature item per member (high)

Short per-character lines in group shots humanised animal faces, turned Fizz and Quartz into girls with bunny ears, swapped Owain’s griffin for an eagle and dropped Paekomei’s skin and horns. Hair colour, skin colour and a signature item per member, plus “only these N”, fixed the finisher shot; Fizz needs her full block even in a group.

- **Use:** 髪の色＋肌の色＋決め手の持ち物を一人ずつ、そしてこのN人だけ
- **Avoid:** one-clause cast lines

### Fizz stays a cute mascot when the anatomy says so (medium)

狂った笑顔 made her manic or edgy, and one detailed neon scene gave her a sexy-CG body. The full block with 小柄なマスコット体型, 出っ歯, a cheerful mischievous grin and “cute mascot, not a realistic or creepy animal” held her on-model even in glossy HD and painterly looks. Styles that force cuteness (chibi baseball) gave the best Fizz.

- **Use:** 元気でいたずらっぽい明るい笑顔 · かわいいマスコットのキャラ、写実的な動物でも不気味でもない · 小柄なマスコット体型
- **Avoid:** 狂った笑顔

### Face the camera on purpose; dark palettes swallow Onyx (medium)

“Turns back toward the camera”, “looks back at the view” and over-the-shoulder all gave back views and hid faces; “faces us” gave face-on. Onyx’s dark skin vanished in dark flat palettes and dark scenes until rim light or glow on her outline was asked for.

- **Use:** こちらを向いている · 輪郭に光る縁取り
- **Avoid:** 振り返る · 肩越し

### Concrete page facts beat abstract effects (inversion, solarize, glitch) (medium)

“Light becomes dark” changed nothing; “black paper, no white anywhere, not an ordinary white-paper manga” gave the inverted manga. Bounded inversions (a split, a sphere, a cut-out, bands) with each character colour given a target colour were followed exactly. Solarization and half-light/half-pixel states never rendered. Skin and eye colours resist inversion.

- **Use:** 紙は真っ黒、白はどこにもない、普通の白い紙の漫画ではない · 赤は青緑に、紫は黄緑に
- **Avoid:** 光と影が逆になる

### What the model adds on its own (medium)

Emblems spread into the scenery as banners, statues and podiums. “Faceless” robots get a single red eye, glowing visor slits or skulls. Unspecified enemies become skeletons. Hoards add gem and coin chests, dark gothic scenes add a black sun, and where signage is allowed the model invents bunny logos and slogans. “Faceless smooth wooden dolls” worked cleanly as rivals.

- **Use:** 敵は顔のない木の人形 · 敵は＿＿だけ (name them)
- **Avoid:** unnamed enemies

### Caveat: short character blocks in later rounds (low)

From about the kart and run-and-gun rounds on, Quartz’s prompts dropped her scaled kobold legs with talons, white inner ears and chest, cargo pants, lever-action gun and grin. The cat-girl (now named Torrent) lost her furred clawed left leg and her right stocking and platform boot from many game-round prompts. Missing features there are prompt omissions, not word failures. Her tail note “wolf tail, not fox” was ignored in 4 of 4 fighting images, so show the tail shape positively instead.

- **Use:** 細くて毛の短いオオカミの尾
- **Avoid:** （キツネではない）

## Later rounds: crops, covers, UI, defeats and costumes (583 images)

### Crops only work when the block stops at the cut (high)

Knee-up, waist-up and bust shots were ignored whenever the character block still described legs, claws, boots or soles (VN, pin-up, odd-genre and camera rounds). The cheetah block with no lower-body detail obeyed the same crop. Strip the block to what is in frame and add a cut line; bust shots also need 手は画面に入らない.

- **Use:** 画面の下端は腰で切れ、腰から下は画面の外 · cropped block with no legs or shoes
- **Avoid:** 上半身 / 膝から上 with a full-body block

### Seated and low-camera poses push described feet at the viewer (high)

Fizz sitting still turned her soles to the camera after the paw-sole phrase was removed; standing fixed it. Talon boots, claws and sneakers near a wide or low camera became oversized foreground objects in covers and game-over shots.

- **Use:** standing pose · leave footwear out of seated or low shots
- **Avoid:** paw-print soles · sitting poses with shoes described

### Positioned UI objects and quoted text render almost every time (high)

Across VN, MOBA, roguelike, puzzle, horror, snap and war-vehicle rounds, UI written as objects with a position and colour (dialogue box with name tab bottom, four skill circles bottom centre, item row top left) rendered exactly. Short Latin text in 「」 spelled correctly; 表示は数字だけ gave clean digits. Strings left out of an allowed-text list became blank boxes, not gibberish.

- **Use:** 画面下に名前タブ付きの会話ボックス · 「MISSION COMPLETE」の文字だけ · 表示は数字だけ
- **Avoid:** naming the game whose UI you want

### Allowed text leaks into the scene; era years get printed (medium)

“Short English words allowed” invited slogans and signs; allowed names reappeared as wall or garden signs; years in the prompt (1994, 1999) showed up as text on props; a UI label word like 信仰心 was printed. Quote the exact strings and say nothing else is written.

- **Use:** 「〜」の文字だけ、他に文字はない
- **Avoid:** 英語の短い単語はOK · years in the prompt

### Photo-native words beat “not a photo” (high)

Instant-camera frames, miniatures, first-person ruins, luxury close-ups and thermal footage stayed photographic even with 写真ではない at the end. Redraw lines only work with a named drawn technique. Pick the render mode on purpose instead of fighting it.

- **Use:** 写真ではなく、〜の線と塗りで画面全体を描き直す
- **Avoid:** photo words + 写真ではない

### “Movie-quality 3DCG” overrides technique words (medium)

Quality words such as 映画品質の3DCG and 高精細 pulled wireframe, hologram and pixel looks back to glossy CG or near-photo painting. Drop quality words when the look is a technique.

- **Use:** the technique alone
- **Avoid:** 映画品質 · 高精細 · masterpiece-style boosts

### Name materials per body part, again (high)

Clay worked only with glass-bead eyes, spatula-grooved hair and a felt dress; generic “all clay” gave a glossy doll. Stained glass, ukiyo-e, voxel and ink styled the background but not the hero when the line said only “she is also X”. Per-part conversions plus allowed colours fixed it.

- **Use:** 目はガラス玉、髪はへらの溝、服はフェルト
- **Avoid:** 彼女も〜でできている alone

### A style palette can beat the hero’s colours (medium)

Sepia, “dull colours”, sunset light and all-grey slots washed out Quartz’s purple, Paekomei’s cyan skin and party portraits. Strict four-colour locks with the hero’s colours remapped worked cleanly. Restate the hero’s key colours when the palette is narrow.

- **Use:** 使う色は〜と〜だけ、彼女の紫の毛皮は〜で塗る
- **Avoid:** セピア色 / くすんだ色 with no colour mapping

### Draw the end moment; name the end state (high)

Defeats, finishers and transformations duplicated the hero when written as motion (“sits, then stands”). Writing the end state (“flame out, sword beside her”, one stance, appears once) gave one clean figure. An afterimage exemption (“except the afterimages, draw her once”) worked.

- **Use:** 画面に一人だけ、一度だけ描く · end-state description
- **Avoid:** 〜して、それから〜

### Boilerplate enemy lines spawn enemies (high)

“The only enemies are faceless shadow monsters” drew monsters in calm scenes; singular “a shadow monster” gave three to five. Only include an enemy line when the scene has enemies; faceless blobs still get two white eyes unless you say “two glowing eyes only” or describe wraith silhouettes.

- **Use:** 敵は顔のない〜だけ only when enemies are wanted
- **Avoid:** shared enemy boilerplate in every wish

### Genre and place words get drawn literally (medium)

“On rails” drew mine or railway tracks; “Las Vegas” always added an Eiffel replica; underworld and catacomb added skulls; “black grass” turned the whole sky black. Describe the picture you want, not the genre term.

- **Use:** concrete scene facts
- **Avoid:** レールの上 · ラスベガス · genre jargon

### Famous layouts still summon famous games (high)

A tank maze with a base, a key/bomb/heart pickup room, falling-block boards and rule tiles recreated well-known games. Swap the signature motif and use your own item list.

- **Use:** own item list and layout
- **Avoid:** classic layout descriptions

### Kemonomimi vs anthro needs its own sentence in groups (high)

In a group shot Onyx turned into a panther beast and Quartz into a dragon until “human face, panther ears only” and “long rabbit ears, white chest fur” were added. Fizz still became a human with bunny ears in groups.

- **Use:** 人間の顔、黒豹の耳だけ
- **Avoid:** one-line group members

### Pose and action verbs beat framing and size words (medium)

Walking away beat a 3/4 front request; clinging beat “smaller than the ball”; a pose clause beat the block’s grin; looking at a gate or climbing gave a back view that hides the face. Put こちらを向いている last when the face matters.

- **Use:** こちらを向いている at the end
- **Avoid:** facing words buried before an action

### Costume and photo modes: name the real materials (high)

Cosplay, fursuit and mascot-costume shots landed when each part was named as a real material (foam head, faux-fur suit, sewn fabric). The word きれい gave a beauty-filter CG look; “plain can, no label or brand” kept shelves clean.

- **Use:** 頭は発泡ウレタン、体はフェイクファー · 無地の缶、ラベルや商標はなく
- **Avoid:** きれい · brand-like props

### Album covers: physical print processes set the look (high)

Duotone ink, copier halftone, instant-camera frame, craquelure and one-light side lighting set the cover reliably, but the hero only took the grain when told (彼女も粗い網点の写真). Short quoted titles rendered cleanly in every style and often became a scene object (neon sign, graffiti).

- **Use:** 彼女も〜の質感 · 「TITLE」
- **Avoid:** 細部は省く alone

### Pin-up matching: hex codes lock frames, expression needs face parts (medium)

In the reference-matching round a dark frame appeared at random until black and white were given as hex codes. A smug closed-eye look needed relaxed closed-eye arcs, raised brows, mouth corners up and a visible tongue; teeth alone read as a snarl.

- **Use:** #1A1A1A / #FFFFFF for frame colours · face-part expression recipe
- **Avoid:** ニヤリ alone

### Camera angles: crops come out one step looser; lens tricks land (high)

Of 50 camera angles, 36 hit and 13 were partial. Named lens tricks (fisheye, tilt-shift, little planet, split diopter, bullet time) landed. Crop shots came out one framing step wider than asked, so ask one step tighter.

- **Use:** 魚眼レンズ · ティルトシフト
- **Avoid:** crop words with full blocks

## Through the game’s rewriter (earlier rounds)

### Turn the whole picture into an object or medium and it lands on every hero (high)

Starting the wish with 画面全体を一枚の〜に (“make the whole picture one …”) and listing material facts worked through the rewriter on every hero, even the photo-leaning Newt: clay, yarn, voxel, vinyl, blueprint, cross-stitch, stained glass, tapestry, Game Boy, risograph, linocut. Photo-of-a-product formats (acrylic stand, plush keychain, felt, can badge, capsule toy) were the most reliable of all.

- **Use:** 画面全体を一枚の〜に：<material facts> · <object> そのものの写真

### Overlays and soft styles stay photo on a photoreal hero (high)

Effects layered on the existing scene (glow fights, woodblock waves, finishers, bokeh, VHS, oil impasto) kept Newt photographic, and oil texture landed on the table rather than him. Newt needs 写真ではなく、実写ではなく、この画風で画面全体を描き直す plus a named new background. The anime-flagged Fizz does not need the clause.

- **Use:** 写真ではなく、実写ではなく、3DCGでもない。画面全体をこの画風で描き直す + a named background
- **Avoid:** an effect-only wish on a photo hero

### The hero’s base leaks back in unless the wish replaces it (high)

Anything the wish does not mention comes from the bio and base prompt: sneakers, goggles and water guns returned unless 裸足 was written, and the base neon street overrode parks, mosaics and macro scenes unless a concrete background was named. Leaving a prop out of a wish can also delete it (comic panels dropped the hero’s guns).

- **Use:** 裸足 · 背景は〜 (a concrete named place)
- **Avoid:** dark grey background / no background clause

### An anchor line keeps the hero; without it the hero is replaced (high)

キャラクターは元のプロンプトの種族・体の色・模様・服をそのまま保つ held species, colours and outfit in every style-library fix. Wishes without it turned the hero into a human boy (vinyl), a boy with a dog (newspaper comic) or a tiny figure in scenery (low-poly 景色). Adding 足の数、四つ足か二本足か kept four-legged Newt four-legged through monster rounds.

- **Use:** キャラクターは元のプロンプトの種族・体の色・模様・服をそのまま保つ（別の動物や人間に変えない） · 種族と体の形（足の数、四つ足か二本足か）はそのまま変えず、服や持ち物を増やさない
- **Avoid:** style wishes with no anchor

### Strict palette locks win; soft ones lose to the hero (high)

Through the rewriter, a hard lock (“only four greens, no other colour at all”, “black and white only”, “only blue and white”) recoloured even the hero, unlike direct renders. Softer lists lost: B/W ink and ink-wash kept Fizz’s lime fur, and “four colours on the character” turned her into an orange dino. A palette list also invents objects (red became guns, a scarf, a moon) until it says “the character’s own colours plus …”.

- **Use:** 色は〜と〜のみ、ほかの色は一切なし · キャラクター自身の色に加えて〜
- **Avoid:** a loose colour list · four colours on the character

### Hardware tells work, era names do not (high)

PS1 (300 polygons, stretched 64px textures, box hands, fog) and PS2 (256px blurry textures, jagged edges) landed. Dreamcast “about 4000 polygons” and N64 smooth-gradient wording came out as modern glossy CG. Same pattern as the direct renders.

- **Use:** 300ポリゴン、64ピクセルの粗い質感を引き伸ばし、箱の手、霧 · 256px blurry textures, jagged edges
- **Avoid:** late-90s, about 4000 polygons

### Similes and display words are drawn literally (high)

“Slightly smeared old TV picture” drew a CRT frame with scanlines. “Like broken glass” drew glass shards. 魚眼 drew a round vignette. A 2000s DeviantArt “white shine band” drew stripes. A billboard without 読める文字なし got real lettering, and 吹き出しなし still left blank bubbles in comic panels.

- **Use:** 大きく傾いた広角の (instead of fisheye) · 読める文字なし on every wish
- **Avoid:** 〜のような (simile) · 魚眼 · old TV picture

### Big concrete structures land; fine techniques vanish (high)

Counted, positioned elements landed almost every time: three stacked circles, colliding beams, black sclera with a white dot, four-sided white eyes with a sweat bead, a sword-flash band without a blade, burst lines from the centre. Fine techniques (stipple, tone scrape, white-ink highlights, thin electric lines, rain, “minimal detail”) read as plain greyscale or nothing.

- **Use:** 中心から白い光が爆発、細く鋭い黒い線が放射状に · 白目が四方に見え、汗が一粒
- **Avoid:** 点描 / トーン削り / 白インクのハイライト

### Some anatomy never lands (high)

Digitigrade legs failed in four wordings (hock, long foot, animal leg, Z-shape, English and Japanese). “Four fingers” drew five. “Head:body 1:7” and “three heads tall” were ignored; only shape words (“huge round head, two-head body”) or an object format changed proportions. Protogen became a rabbit in a visor.

- **Use:** 頭は大きなまん丸で体は2頭身 (shape words)
- **Avoid:** digitigrade legs · four fingers · numeric head ratios

### A flat-2D anime clause flips semi-CG effects to cel (high)

The same ten anime face effects rendered as realistic/CG (owner: “w21 looked realistic/CG”) and as clean cel once the flat 2D anime clause was added in w22, with the effects kept. Side costs: heart pupils became spirals and yandere lines faded.

- **Use:** 写実的ではなく、3DCGでもない。画面全体を平面的な2Dのアニメの一場面として、くっきりした線画とセル塗りで

### Name the colour, the hand and the camera, then reroll (medium)

Omitting fur colour let Fixer drift to a spotted leopard; 黒い毛 fixed it. 白いスーツ recoloured the base suit. Naming which hand holds the hilt plus a fully white lens gave the owner’s “There we go”. Dropping the ultra-low camera line also removed Owain’s gold claws. The same wish varied between runs, so reroll a single bad result instead of rewording.

- **Use:** 黒い毛 · 右手で柄を握り
- **Avoid:** rewording after one bad roll

### The rewriter adds photo polish and drops soft words (medium)

In the captured sim prompts the rewriter added mist, bloom and “editorial photograph feel”, paraphrased “no realism” into vaguer wording and once dropped it entirely. “Semi-realistic, ArtStation, volumetric fog” in a wish beat a trailing “no realism, no 3D”. Keep the anti-realism clause early and avoid realism vocabulary anywhere in the wish.

- **Use:** put リアルさなし、3Dなし near the start
- **Avoid:** semi-realistic / ArtStation / volumetric fog

## Lookalike traps

These setups recreated famous characters or games in tests. Avoid them or change the signature motif:
- A sleeveless gi, taped wrists and bare feet in a 90s fighting look (drew a famous fighter).
- Dot mazes, tank mazes with a base, loop roads with rings, falling-block boards, key/bomb/heart pickup rooms, 1986-style castle corridors.
- A purple dragon in a meadow; a blue fast animal with rings; a pink round hero.
- Magical girls with sailor collars, tiaras or twin buns; a winged gold heart compact.
- Describing a famous hero in order to exclude them (it summons them). Say 一人だけ／このN人だけ instead.
- Famous places by name (Las Vegas brought an Eiffel replica every time).
