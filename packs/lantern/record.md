# lantern の制作記録

同じ作り方と条件で作った画像のまとまり（制作単位）ごとに書く。

## concept-2026-12

| 項目 | 内容 |
| --- | --- |
| 画像 | `concept.jpg` |
| 日付 | 2026-12-30 |
| 作り方 | AI生成。加工なし |
| 道具とモデル | Antigravity CLI 1.6.4、`gemini-nano-banana-3`（[手引き](../../methods/agy-nano-banana.md)） |
| 参照した画像 | 同じ方法で作った最初の案1枚。外部の画像は使っていない |
| 選んだ人 | witchcraze |
| ライセンス | LicenseRef-Nano-Banana-Output |

### 画風を選んだ理由

同じ場面をドット絵調、太線の平塗り、水彩の絵本調、木版画調の4つで描き、party2reの戦闘と交流広場の画面に実寸で置いて比べた。40pxに縮むと、ドット絵調以外の3つは人物がほとんど同じに見えた。ドット絵調だけは画風が残り、小さなドット絵だった原典の雰囲気にも合う。縮小するとドットの大きさは揃わないため、厳密なドット絵とはしない。

### 指示文

最初の案。

```text
One wide 16:9 key-art scene for an original fantasy browser role-playing game, seen straight from the side at eye level like a stage.
Left, standing on the ground line and facing right: a young adventurer warrior with a round wooden shield, a short plain sword, a scarf and simple leather and iron armour, about two and a half heads tall, both feet visible.
Centre: one small low jelly creature, an original design: a squat, lopsided, translucent mound with a dark core and pebbles and leaves caught inside it, no face, no teardrop tip.
Right: one large beast three times the warrior's height, an original design: a mossy stone-backed boar with branching roots for tusks, all four feet on the same ground line.
Behind them: a small market town square at dusk with a well, tiled roofs and warm lantern light; quiet, low-contrast and darker than the figures; the ground fills the lower 40 percent.
Light comes from the upper left. Every figure is fully visible, does not overlap another, and has a clear simple silhouette that is still readable when shrunk to 48 pixels.
Original designs only, resembling no existing game or character. No text, no letters, no logo, no watermark, no frame, no interface.
Style: high-resolution pixel art with large, clean, deliberate pixels, a limited palette of about 32 colours, dark navy outlines, two-step shading and no blur.
```

最初の案を参照画像に渡し、次の文に `README.md` の画風の文を続けて `concept.jpg` を作った。

```text
The attached reference image sets the style. Make the final key art of the set in that style, as one wide 16:9 scene seen straight from the side at eye level like a stage.
On one ground line, left to right, every figure complete, none overlapping another, with clear space between them: a young male warrior with a round wooden shield and a short sword held close, red scarf; a young woman mage with a wide-brimmed indigo hat, an ochre robe and a short staff held upright; both face right. Then, facing left: a small squat jelly mound, teal, with a dark core and pebbles inside, without a face; a medium creature at the height of the people, a round moth-owl with folded dusty wings and lantern-yellow eyes; one large mossy stone-backed boar, twice the height of the people, with root-like tusks.
Behind them the market town square at dusk with a well, tiled roofs and lanterns, darker, softer and lower in contrast than the figures. The plain paved ground fills the lower 40 percent.
```
