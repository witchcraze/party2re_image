# morningglory（朝のあさがお）

夜明けの光の中の、みずみずしいパック。現代の高精細ドット絵で、表情とポーズが明るい。名前とIDは仮で、公開するまで変えられる。画風の基準は [concept.jpg](concept.jpg)、作った過程は [records/](records/) にある。

![コンセプトイメージ](concept.jpg)

## 特徴

- 細かいドットで描き込んだ、3〜4段の豊かな陰影。
- 人物は2.5頭身。大きな目と、動きのある表情。
- 背景は、朝もやで淡くして、人物を引き立てる。

## 画風

- **輪郭と光**: 濃い赤茶 `#2E1A17` で全体を囲み、中の線より少し太くする。光は左上の低い朝日で、そこに薄い金色の縁が付く。影は少し青い。
- **形**: 人物は2.5頭身で、頭を大きくする。武器や尾を体から離さない。細部は少なく、大きくする。
- **色**: 澄んだ色。題材ごとに、はっきり違う色を使う。
- **向き**: 人物は右、モンスターは左。
- **背景**: 日の出直後。淡い金と桃色の空、長くやわらかい光、少しの朝もや。屋内は、窓から朝日が入る。

生成サービスで作るときは、`concept.jpg` を参照画像に渡す。

### 画風の文

題材の説明のあとに、そのまま付ける。

```text
Style, the same for every picture of this set: modern high-definition pixel art, finely crafted from small, deliberate square pixels; clear, fresh colours with rich shading in three or four steps; a continuous dark warm-brown outline (#2E1A17) around every subject, a little thicker than the lines inside; fresh early-morning light from the upper left with a thin pale-gold rim there and soft cool shadows; crisp edges without blur or dithering. Few and large details.
Proportions: people are two and a half heads tall with a large head, big bright eyes, a lively face and short sturdy limbs. Every subject has one compact silhouette, with weapons, tails and cloth held close to the body, so that it can still be told apart when it is 40 pixels tall.
Every design is original and resembles no existing game, film, brand or character. The picture holds no text, letters, numbers, logo, watermark, frame or interface.
```

### 背景の文

背景のときに、[指示文の型](../../methods/batch-gpt-image.md#背景)に入れる。

```text
Early morning just after sunrise, as in the reference: a pale gold and rose sky, long soft light from the upper left and a little mist; indoors, low morning sunbeams fall through the windows. This is scenery behind figures, so it stays quieter than they are: paler, with thin soft lines slightly darker than the colour beside them instead of dark outlines, and gentle contrast. Take the technique and the light from the reference, not its gate, castle, banners, flowers or framing branches.
```

## 出どころ

| 揃えるもの | このパック |
| --- | --- |
| 作成経路 | OpenAIのgpt-image（ChatGPTのdot、Codex）によるAI生成 |
| ライセンス | [LicenseRef-OpenAI-Image-Output](../../LICENSES/LicenseRef-OpenAI-Image-Output.txt) |
| 作者 | witchcraze |

どれかが違う画像は、このパックに入れない（[揃えるもの](../../methods/workflow.md#1つのパックで揃えるもの)）。16pxのマークはSVGで描くので、別のパックにする。
