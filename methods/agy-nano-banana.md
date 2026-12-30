# agy + Nano Banana

Antigravity CLI（`agy`）を文字だけの指示で呼び、Nano Bananaに描かせる。AIエージェントからもそのまま使える。

2026-12-30に、Linux、`agy` 1.6.4、画像モデル `gemini-nano-banana-3` で確かめた。ほかのOSでは試していない。

## 必要なもの

- `agy` と、ログイン済みのGoogleアカウント。料金プランと上限は変わるため、[公式の説明](https://antigravity.google/docs/plans/)を見る。

## 手順

1. パックの `README.md` にある画風の文と `concept.jpg` を用意する。
2. 小さな絵は、1枚に6〜8体を並べて描かせる。題材の説明に続けて、次を書く: 「間を広く空けて横に並べる。背景は単色のマゼンタ `#FF00FF` だけ。影、地面、光を描かない。題材にマゼンタや赤紫を使わない」。赤紫の題材だけは、地を緑 `#00FF00` にする。
3. 次の形で呼ぶ。

```sh
agy --sandbox --new-project --model gemini-4-neon-high --output-format json -p \
  "Use the generate_image tool exactly once to make this image, name it NAME, wait until it is finished, and then stop.
Pass the prompt on word for word. Do not run any other tool than needed for that.
Reference image, to be passed to the generator: <concept.jpgの絶対パス>

（指示文）"
```

4. できた画像を保管場所から取り出し、人が見て選ぶ。
5. 地の色に近い画素を透過し、縁に残った地の色を抜き、1体ずつ切り分けて、正方形の下辺に足を揃える。画像編集ソフトでも、AIエージェントに処理を書かせてもよい。

## 確かめたこと

- **呼び出し**: 画像を作れるのは `image-generator` サブエージェントだけ。「サブエージェントを使うな」と書くと、何も作らずに終わる。
- **成否**: 失敗しても `status` は `SUCCESS` になる。画像ファイルの有無で判断する。
- **置き場所**: `~/.gemini/antigravity-cli/brain/<conversation_id>/`。応答より少し遅れて現れることがある。
- **出力**: 1344×756のJPEG。21:9を頼んでも同じだった。背景の透過は得られない。
- **参照画像**: ファイルの絶対パスを書くと、画風もデザインもほぼ保たれる。
- **切り抜き**: マゼンタ（`#FF00FF`）一色の地に、影なしで間を空けて並べさせると、地がほぼ均一になり、色の差だけで切り分けられた。
- **まとめ描き**: 3体を1枚に描かせて切り分けられた。6〜8体はまだ試していない。
- **時間と混雑**: 1枚約1分。4つ同時に呼ぶと503（`No capacity available`）が増えた。少し待てば通る。
- **上限**（契約によって変わる）: 約40分で13枚を作ると `429 RESOURCE_EXHAUSTED` になり、回復まで約4時間半と出た。`agy usage` の残量には現れない。応答の書き方は毎回違うため、`429`、`RESOURCE_EXHAUSTED`、`ResourceExhausted`、`exhausted your capacity` のどれかがあれば上限と見なし、書かれた回復時刻まで呼ばない。混雑の503とは区別する。

## 調べたこと

- 上限の公式な数値は見つからなかった。[ほかの利用者](https://github.com/google-antigravity/antigravity-cli/issues/2455)は、1回の枠を7〜9枚前後と推定している。
- 直前に作った絵を次々に参照すると、画風が少しずつずれるという報告がある。基準の絵を毎回渡し、画風の文を変えない。
- 影を描かせると、切り抜いた縁に色が残る（[Rosebudの記録](https://rosebud.ai/engineering/building-ai-asset-pipeline)）。

## 規約

使う前に、[Antigravity](https://antigravity.google/terms)、[Google](https://policies.google.com/terms)、[生成AIの禁止事項](https://policies.google.com/terms/generative-ai/use-policy)の規約を読む。このプロジェクトは、規約が触れていない用途の可否を述べない。画像には `LicenseRef-Nano-Banana-Output`（`LICENSES/`）を付ける。
