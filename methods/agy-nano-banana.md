# agy + Nano Banana

Antigravity CLI（`agy`）を文字だけの指示で呼び、Nano Bananaに描かせる。AIエージェントからもそのまま使える。

2026-12-30に、Linux、`agy` 1.6.4、画像モデル `gemini-nano-banana-3` で確かめた。ほかのOSでは試していない。

## 必要なもの

- `agy` と、ログイン済みのGoogleアカウント。料金プランと上限は変わるため、[公式の説明](https://antigravity.google/docs/plans/)を見る。

## 手順

1. パックの `README.md` にある画風の文と `concept.jpg` を用意する。
2. 1枚に1つのIDを描かせる。人物や敵は縦横比 `1:1` とし、指示文の最初に `Use Nano Banana 3 to create a PNG with a transparent background.`、題材の説明のあとに `An isolated subject on a transparent background, with no shadow, ground or glow.` と書く。モデル名とPNGの両方を明示する。場所の背景は `16:9` にする。
3. 次の形で呼ぶ。

```sh
agy --sandbox --new-project --model gemini-4-neon-high --output-format json -p \
  "Use the generate_image tool exactly once to make this image, name it NAME, wait until it is finished, and then stop.
Set AspectRatio to 1:1. Pass the prompt on word for word. Do not run any other tool than needed for that.
Reference image, to be passed to the generator: <concept.jpgの絶対パス>

（指示文）"
```

4. できた画像を保管場所から取り出し、人が見て選ぶ。人物や敵は、透過を持つPNGであることを確かめる。JPEGや、市松模様が絵として描かれたものは使わない。採用したら、パックの大きさに縮小する。

## 確かめたこと

- **呼び出し**: 画像を作れるのは `image-generator` サブエージェントだけ。「サブエージェントを使うな」と書くと、何も作らずに終わる。
- **成否**: 失敗しても `status` は `SUCCESS` になる。画像ファイルの有無で判断する。
- **置き場所**: `~/.gemini/antigravity-cli/brain/<conversation_id>/`。応答より少し遅れて現れることがある。
- **指定できること**: `generate_image` に渡せるのは、指示文、保存名、参照画像（最大3枚）、縦横比（`1:1`、`2:3`、`3:2`、`3:4`、`4:3`、`9:16`、`16:9`。省くと `1:1`）だけ。解像度、形式、透過の項目はない。
- **出力**: 透過を頼まずに `16:9` で作った13枚は、1344×756のJPEGだった。
- **参照画像**: ファイルの絶対パスを書くと、画風もデザインもほぼ保たれる。
- **時間と混雑**: 1枚約1分。4つ同時に呼ぶと503（`No capacity available`）が増えた。少し待てば通る。
- **上限**（契約によって変わる）: 約40分で13枚を作ると `429 RESOURCE_EXHAUSTED` になり、回復まで約4時間半と出た。`agy usage` の残量には現れない。応答の書き方は毎回違うため、`429`、`RESOURCE_EXHAUSTED`、`ResourceExhausted`、`exhausted your capacity` のどれかがあれば上限と見なし、書かれた回復時刻まで呼ばない。混雑の503とは区別する。

## 調べたこと

- 透過は設定する項目がないため、指示文で頼む。「Nano Banana 3を使って、背景が透明なPNGを作成して」と明示すると透過画像ができた、という報告がある（参考: [利用者の投稿](https://www.reddit.com/r/google_antigravity/comments/1ygs7nd/nanobanana3_in_antigravity/)）。モデル自体は[透過出力に対応している](https://docs.cloud.google.com/gemini/platform/models/capabilities/gemini-image-generation-best-practices)。同じモデルを使う[Web版](antigravity-web.md)では透過PNGになった。`agy` ではまだ試していない。
- 上限の公式な数値は見つからなかった。[ほかの利用者](https://github.com/google-antigravity/antigravity-cli/issues/2455)は、1回の枠を7〜9枚前後と推定している。
- 直前に作った絵を次々に参照すると、画風が少しずつずれるという報告がある。基準の絵を毎回渡し、画風の文を変えない。

## 規約

使う前に、[Antigravity](https://antigravity.google/terms)、[Google](https://policies.google.com/terms)、[生成AIの禁止事項](https://policies.google.com/terms/generative-ai/use-policy)の規約を読む。このプロジェクトは、規約が触れていない用途の可否を述べない。画像には `LicenseRef-Nano-Banana-Output`（`LICENSES/`）を付ける。
