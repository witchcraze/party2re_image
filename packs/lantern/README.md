# lantern（夕暮れのランタン）

party2reの標準パックの候補。名前とIDは仮で、公開するまで変えられる。画風の基準は [concept.jpg](concept.jpg)、作った過程は [record.md](record.md) にある。

## 特徴

- 夕暮れの町と、ランタンの明かりを基調にした、温かいドット絵風のパック。
- 40pxまで縮めても、輪郭と色で人物や敵を見分けられることを優先する。
- 暗い画面の上で、文字を読む邪魔をしない背景にする。

## 画風

- **見え方**: 高解像度のドット絵**風**。厳密なドットの格子は守らず、縮小はなめらかに行う。
- **輪郭と光**: 濃紺 `#14162B` で全体を囲む。陰は2段、光は左上。ぼかしとグラデーションは使わない。
- **形**: 人物は2.5頭身。武器や尾を体から離さず、まとまった形にする。正方形に収めるため、張り出すと本体が小さくなる。
- **色**: 全体は土の色。題材ごとに目立つ色を1つ持たせ、輪郭と色で見分けられるようにする。
- **向き**: 人物は右、モンスターは左。
- **背景**: 夕暮れの暗さで、人物より明暗差を小さくする。地面は下から40%で、模様を控える。
- **マークと状態**: 16pxで見せるため、生成せずSVGで描く。

生成サービスで作るときは、`concept.jpg` を参照画像に渡し、題材の説明のあとに次の文をそのまま付ける。

```text
Style, the same for every picture of this set: a high-resolution pixel-art look with clean, deliberate square pixels; a limited palette of about 32 colours; a continuous dark navy outline (#14162B) around every subject; flat areas with two-step shading; one light from the upper left with a thin pale edge there; crisp edges without blur, gradients or dithering. Colours are earthy and warm, with one saturated accent per subject.
Proportions: people are two and a half heads tall with large heads, simple faces and sturdy limbs. Every subject has one clear, compact silhouette, broad rather than thin, with weapons, tails and cloth held close to the body, so that it can still be told apart when it is 40 pixels tall.
Every design is original and resembles no existing game, film, brand or character. The picture holds no text, letters, numbers, logo, watermark, frame or interface.
```

## ライセンス

[LicenseRef-Nano-Banana-Output](../../LICENSES/LicenseRef-Nano-Banana-Output.txt)。違う条件の画像を加えるときは、`record.md` の制作単位を分けて書く。
