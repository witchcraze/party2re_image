# sunflower（昼のひまわり）

絵本のような、明るい昼のパック。名前とIDは仮で、公開するまで変えられる。画風の基準は [concept.jpg](concept.jpg)、作った過程は [records/](records/) にある。

![コンセプトイメージ](concept.jpg)

## 特徴

- 太い輪郭、平らな塗り、大きな頭の、親しみやすい絵。
- 人物は2頭身で、40pxまで縮めても顔と持ち物が分かる。
- 人物と敵は明るく、背景は日陰のように落ち着かせて、人物と文字を引き立てる。

## 画風

- **輪郭と光**: 濃い茶 `#3B1A0A` の、太く均一な線で全体を囲む。中の線は同じ色で細くする。陰は1段、光は左上。質感、グラデーション、ドットは使わない。
- **形**: 人物は2頭身で、頭と目を大きくする。細部は少なく、大きくする。武器や尾を体から離さない。
- **色**: 明るく澄んだ色を、広い面で塗る。
- **向き**: 人物は右、モンスターは左。
- **背景**: 昼の景色を、涼しい日陰の色で描く。コンセプトイメージの背景より暗く、くすませる。地面は下から40%で、模様を控える。
- **マークと状態**: 16pxで見せるため、生成せずSVGで描く。

生成サービスで作るときは、`concept.jpg` を参照画像に渡し、題材の説明のあとに次の文をそのまま付ける。

```text
Style, the same for every picture of this set: a cheerful daylight storybook look; one very thick, even, dark brown outline (#3B1A0A) around every subject and thinner lines of the same colour inside; large flat areas of clear, bright colour with a single soft shadow tone; one light from the upper left; no texture, gradients, blur or pixel art. Few and large details.
Proportions: people are two heads tall with a very large head, a simple friendly face, big eyes and short sturdy limbs. Every subject has one compact silhouette, with weapons, tails and cloth held close to the body, so that it can still be told apart when it is 40 pixels tall.
Every design is original and resembles no existing game, film, brand or character. The picture holds no text, letters, numbers, logo, watermark, frame or interface.
```

## ライセンス

[LicenseRef-OpenAI-Image-Output](../../LICENSES/LicenseRef-OpenAI-Image-Output.txt)。違う条件の画像を加えるときは、記録を分けて書く。
