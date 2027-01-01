# moonflower（月夜のよるがお）

月夜の、少しダークファンタジーなパック。妖しく、優美で、残酷な絵は含まない。名前とIDは仮で、公開するまで変えられる。画風の基準は [concept.jpg](concept.jpg)、作った過程は [records/](records/) にある。

![コンセプトイメージ](concept.jpg)

## 特徴

- 深い宝石の色と、青緑、赤紫、淡い金の光。
- 人物は2頭身。落ち着いた表情と、光る大きな目。
- 暗い背景でも沈まないように、輪郭のすぐ内側に淡い藤色の縁を入れる。

## 画風

- **輪郭と光**: 黒に近い藍 `#140E2A` で全体を囲み、すぐ内側の両側に、淡い藤色の細い縁を入れる。題材ごとに、光る所を1つだけ持たせる。光を輪郭の外へ漏らさない。透けた背景の上で、にじんで見えるため。
- **形**: 人物は**ちょうど2頭身**。頭をとても大きく、体は短くがっしりさせる。細身や長い脚にしない。曲線を優美にし、飾りは大きなものを少しだけにする。
- **色**: 深い宝石の色に、黒紫の影。**全員を紫にしない。** 紅、琥珀、翠、瑠璃、骨の白、赤銅などを、題材ごとに主な色として変える。
- **向き**: 人物は右、モンスターは左。
- **背景**: 夜。月と、少しの暖かい窓やランプ。人物より暗く、明暗差を小さくするが、何の場所かは分かるようにする。昼のはずの場所も夜に描く。

生成サービスで作るときは、`concept.jpg` を参照画像に渡す。

### 画風の文

題材の説明のあとに、そのまま付ける。

```text
Style, the same for every picture of this set: modern high-definition pixel art, finely crafted from small, deliberate square pixels; elegant, mysterious and a little dark, never gory and never silly; deep jewel colours with black-violet shadows in three or four steps; a continuous near-black indigo outline (#140E2A) around every subject and, just inside it on both sides, a thin pale-lilac rim light that separates the subject from darkness; one radiant accent in teal, magenta or pale gold on each subject. Light stays inside the outline: no halo, sparks or glow around the subject. Graceful curves, ornament as a few bold shapes, crisp edges without blur or dithering.
Proportions: people are exactly two heads tall with a very large head, big luminous eyes, a calm face and a short, compact, sturdy body, covered by their clothes. Every subject has one compact silhouette, with weapons, tails and cloth held close to the body, so that it can still be told apart when it is 40 pixels tall.
Every design is original and resembles no existing game, film, brand or character. The picture holds no text, letters, numbers, logo, watermark, frame or interface.
```

### 背景の文

背景のときに、[指示文の型](../../methods/batch-gpt-image.md#背景)に入れる。

```text
Night, as in the reference: a deep violet-blue sky, moonlight and a few warm windows or lamps; indoors, candles and lamps light a dim room and the windows show the night. This is scenery behind figures, so it stays quieter than they are: dark, simple, with thin lines only and low contrast, yet the place and its few objects can still be recognised. Take the technique and the light from the reference, not its gate, castle, banners, flowers or framing branches.
```

## 出どころ

| 揃えるもの | このパック |
| --- | --- |
| 作成経路 | OpenAIのgpt-image（ChatGPTのdot、Codex）によるAI生成 |
| ライセンス | [LicenseRef-OpenAI-Image-Output](../../LICENSES/LicenseRef-OpenAI-Image-Output.txt) |
| 作者 | witchcraze |

どれかが違う画像は、このパックに入れない（[揃えるもの](../../methods/workflow.md#1つのパックで揃えるもの)）。16pxのマークはSVGで描くので、別のパックにする。
