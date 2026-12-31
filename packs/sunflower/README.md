# sunflower（昼のひまわり）

絵本のような、明るい昼のパック。名前とIDは仮で、公開するまで変えられる。画風の基準は [concept.jpg](concept.jpg)、作った過程は [records/](records/) にある。

![コンセプトイメージ](concept.jpg)

## 特徴

- 太い輪郭、平らな塗り、大きな頭の、親しみやすい絵。
- 人物は2頭身で、40pxまで縮めても顔と持ち物が分かる。
- 人物と敵は明るく、背景は線を細くして、人物を引き立てる。

## 画風

- **輪郭と光**: 濃い茶 `#3B1A0A` の、太く均一な線で全体を囲む。中の線は同じ色で細くする。陰は1段、光は左上。質感、グラデーション、ドットは使わない。
- **形**: 人物は2頭身で、頭と目を大きくする。細部は少なく、大きくする。武器や尾を体から離さない。
- **色**: 明るく澄んだ色を、広い面で塗る。
- **向き**: 人物は右、モンスターは左。
- **背景**: コンセプトイメージと同じ、明るく暖かい昼の光で描く。線は人物より細く、周りの色より少し濃いだけにする。地面は下から40%で、壁より濃い中間の色にし、模様を控える。文字を読みやすくするために絵を暗くしない。それは画面側が受け持つ。

生成サービスで作るときは、`concept.jpg` を参照画像に渡し、題材の説明のあとに次の文をそのまま付ける。

```text
Style, the same for every picture of this set: a cheerful daylight storybook look; one very thick, even, dark brown outline (#3B1A0A) around every subject and thinner lines of the same colour inside; large flat areas of clear, bright colour with a single soft shadow tone; one light from the upper left; no texture, gradients, blur or pixel art. Few and large details.
Proportions: people are two heads tall with a very large head, a simple friendly face, big eyes and short sturdy limbs. Every subject has one compact silhouette, with weapons, tails and cloth held close to the body, so that it can still be told apart when it is 40 pixels tall.
Every design is original and resembles no existing game, film, brand or character. The picture holds no text, letters, numbers, logo, watermark, frame or interface.
```

## 出どころ

| 揃えるもの | このパック |
| --- | --- |
| 作成経路 | OpenAIのgpt-image（ChatGPTのdot、Codex）によるAI生成 |
| ライセンス | [LicenseRef-OpenAI-Image-Output](../../LICENSES/LicenseRef-OpenAI-Image-Output.txt) |
| 作者 | witchcraze |

どれかが違う画像は、このパックに入れない（[揃えるもの](../../methods/workflow.md#1つのパックで揃えるもの)）。16pxのマークはSVGで描くので、別のパックにする。
