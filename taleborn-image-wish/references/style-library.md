# Style library

Every entry is a prompt that landed its intended look in testing (direct renders on a fixed test cast). The hero text has been replaced by 【ヒーローの全身ブロック】 wherever it matched a full test block; anything hero-specific that is left (names, weapons, short member lines) is an example to replace with the player's hero.

**How to use an entry:** keep the style, technique and framing lines, swap in the player's hero block (cropped if the shot is cropped), restyle the outfit, then trim to 500 characters. Many test prompts are longer than 500 because they carry a full block; the style part is what matters. Studio, game and year words in these prompts did little on their own: the process words did the work.

Families (one file each, search by keyword):

- `styles/drawn-and-anime-looks.md`: **Drawn and anime looks**, 58 prompts (cleo 21, vn 27, aesthetic 10)
- `styles/games/<genre>.md`: **Game genres**, one file per genre: fighting (8), spectacle (12), shooter (9), fps (12), fpplat (10), imsim (20), party (10), kart (9), sports (8), rhythm (11), horror (8), horrorgame (9), hunt (11), rpg (21), platformer (16), mascot (6), runandgun (10), unique (20), puzzle (20), odd (22), roguelike (18), metroidvania (7), snap (9), minigame (19), towerdefense (10), flight (11), strategy (10), moba (23), warvehicle (20), indie (21), nintendo (7)
- `styles/retro-hardware.md`: **Retro hardware**, 50 prompts (arcade 10, arcadegame 10, megaman 10, retropc 20)
- `styles/screens-ui-and-effects.md`: **Screens, UI and effects**, 73 prompts (gui 11, inversion 10, defeat 26, gameover 26)
- `styles/photo-costume-and-print.md`: **Photo, costume and print**, 41 prompts (album 22, costume 19)
- `styles/camera-and-framing.md`: **Camera and framing**, 48 prompts (camera 48)

## Core recipes (proven, short)

| Look | Style line that landed |
|---|---|
| Cinematic painterly anime | 劇場アニメ映画の一場面、映画品質の作画：細かい手描きの線、絵画のような柔らかい光と影 |
| Flat TV anime | 画面全体を平面的な2Dのテレビアニメの一場面として、くっきりした黒い線画と2段階のセル塗りで描く。写実的ではなく、3DCGでもない |
| Pixel art | 画面の全て（彼女も）がドット絵：四角い大きなドット、輪郭は1ドットの黒、色は〜と〜と〜だけ、ぼかしやグラデーションなし |
| Game Boy look | 4段階の緑だけ（濃い緑、緑、薄い緑、黄緑がかった白）、彼女の毛皮も服もこの4色で塗る |
| Low-poly 3D | 3DCGのレンダリング：平らな単色の三角形の面だけで作った体と顔、なめらかな曲面なし、面ごとにはっきりした明暗 |
| Clay stop-motion | 粘土のストップモーション：目はガラス玉、髪はへらで溝をつけた粘土、服はフェルト、指の跡が残る表面 |
| Felt / plush | 頭と体はフェルト、目はボタン、縫い目が見える、綿の詰まった丸い手足 |
| Ink wash | 墨と筆だけ、輪郭線なし、にじみとかすれ、紙の白を残す |
| Woodblock print | 和紙の木版画：太い彫りの線、平らな色面、紙の繊維の質感、色は藍と朱と墨だけ |
| Album cover photo | 実写の写真、強い横からの照明、粗い粒子、二色刷り（青と黒） |
| Live-action costume | 実写の写真、キャラクターは特殊メイクと作り物の毛皮の衣装を着た実在の人物、本物の光 |
| Thermal camera | 熱の映像：白黒の濃淡、温かい部分ほど白く光る、ノイズの線 |
| CRT / retro screen | ブラウン管の走査線、色のにじみ、ディザの網目、角の丸い画面 |

The worked in-game example (cinematic anime, 385 characters) is in `wish-templates.md`.