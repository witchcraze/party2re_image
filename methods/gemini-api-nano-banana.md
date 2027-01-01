# Gemini API + Nano Banana 3

Gemini APIを直接呼び、まとめて描かせる。多くの画像を、上限の回復を待たずに作るときに使う。費用は使った分だけかかる。

2027-01-01に、Linux、`gemini-nano-banana-3` で確かめた。

## 必要なもの

- 請求先を設定したGoogle Cloudのプロジェクトと、そのAPIキー。作り方は[公式の説明](https://ai.google.dev/gemini-api/docs/api-key)を見る。キーはリポジトリの外に置き、本人だけが読めるようにする。
- 支出の上限。AI StudioのSpendの画面で決めてから始める。

## 手順

1. パックの `README.md` の画風の文と `concept.jpg` を用意し、IDごとの見た目を英語で1文書く。
2. 1つの要求に1つのID。`contents` に指示文と `concept.jpg` を入れ、`generationConfig` を次のようにする。背景は `"aspectRatio": "16:9"` とし、`background` を省く。

```json
{"responseModalities": ["IMAGE"], "imageConfig": {"aspectRatio": "1:1", "imageSize": "1K", "background": "transparent"}}
```

3. まず2、3枚を `models/gemini-nano-banana-3:generateContent` で作り、画風と費用を確かめる。
4. 残りは、1行に1つの `{"key": "<ID>", "request": {…}}` を並べたJSONLをFile APIで送り、`:batchGenerateContent` に渡す。できたら結果のファイルを受け取り、`key` でIDと結び付ける。
5. 似た題材の[系列](subjects.md#系列)は、元の絵を採用してから、それを2枚目の参照画像にして、次のバッチで作る。
6. 1枚ずつ見て選ぶ。合わない絵は、指示文を直して次のバッチに入れる。縮小と記録は[ほかの方法](batch-gpt-image.md#1回分の手順)と同じ。

## 確かめたこと

- **透過**: `background` の指定は、バッチでも効く。試した200枚余りは、すべて背景の透けたPNGになった。
- **費用**: バッチで1枚あたり約$0.025（絵のほかに、考える処理と入力の分を含む）。通常の呼び出しは約$0.045。
- **時間**: 20枚のバッチは約3分、199枚も約3分だった。公式の説明では、最大24時間。
- **背景**: 参照画像の町を写しやすい。`do not copy its buildings, well or layout` と書くと、場所ごとに違う絵になった。雪や砂の明るい地面は、暗い色を名指しする。
- **直しが要った例**: 暗い題材は縁が沈む。医術師に赤い十字が付く。道具の組み合わせで、有名な映画の人物に似る。

## 規約

[Gemini APIの追加規約](https://ai.google.dev/gemini-api/terms)と[生成AIの禁止事項](https://policies.google.com/terms/generative-ai/use-policy)を読む。このプロジェクトは、規約が触れていない用途の可否を述べない。画像には `LicenseRef-Nano-Banana-Output`（`LICENSES/`）を付ける。
