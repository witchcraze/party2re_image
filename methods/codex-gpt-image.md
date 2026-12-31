# Codex + gpt-image

手元のCodex CLIに頼み、付属の `image_gen` で描かせる。APIキーは要らず、ChatGPTの有料プランの枠を使う。

2026-12-31に、Linux、Codex CLI 0.180.0 で確かめた。

## 必要なもの

- Codex CLIと、ChatGPTの有料プランでのログイン。[画像を作ると、枠の減りが平均3〜5倍速くなる](https://developers.openai.com/codex/pricing)。

## 手順

1. 空の作業フォルダを作り、指示文を `prompt.txt` に書く。最初に、道具の使い方を指示する。

```text
Use the built-in image_gen tool exactly once to make the image below. The attached picture is a reference for the style only. Pass the description on word for word. Do not edit, retouch or regenerate it, and do not write any code. Then copy the generated file unchanged to ./<ID>.png and stop. If the tool fails or a limit is reached, report the exact message and stop.
```

2. 人物や敵は、続けて次の文と、題材、向き、パックの画風の文を書く。

```text
Square picture on a genuinely transparent background (PNG with alpha), with no shadow, ground, glow or scenery. One single subject, complete, nearly filling the picture: leave about 4 percent of the height empty below its feet or base and a thin clear margin on the other sides, so that no outline touches the edge.
```

3. パックの `concept.jpg` を参照画像に付けて呼ぶ。

```sh
codex exec --skip-git-repo-check -s workspace-write --effort low -i <concept.jpgのパス> - < prompt.txt
```

4. 人物は160×160、敵は320×320に縮小する。背景は**1344×756に縮小する**。生成されたままの1672×941は、16:9よりわずかに縦長で、party2reの検査に落ちる。

## 確かめたこと

コンセプトを含めて11枚を作り、失敗はなかった。

- **時間**: 1枚約1分。6枚を同時に頼んでも約1分で、すべて成功した。
- **出力**: 人物と敵は1254×1254、背景は1672×941のPNG。元の大きさは1MBほど。
- **透過**: 人物と敵の6枚は、どれも背景が完全に透けた。題材の内側は、透明度が253〜254になる。見た目には分からない。
- **容量**: 縮小すると、人物は約32KB、敵は64〜107KB。
- **余白**: 余白を指定しないと、足の輪郭が下の端にかかった。指定すると収まった。横に広い題材は中央に置かれ、下に約13%空くので、透明な余白の中で下へ動かす。
- **背景**: 明るさは、色を具体的に書くとよく従う。暗い石板の色と書くと夜のようになり、「コンセプトと同じ暖かい昼の光」と書くと画風に合った。線は「太い輪郭の代わりに、隣の色より少し濃い細い線」と書くと細くなった。
- **モデル**: 道具の応答は、モデルの版を示さない。画像の来歴の情報（C2PA）には `gpt-image` とだけある。縮小すると、来歴の情報は残らない。
- **上限**: 1回に何枚作れるかは、まだ分からない。上限になったら、回復まで呼ばない。

ブランチのpushとPull RequestまでCodexに任せることは、まだ試していない。

## 規約

使う前に、[利用規約](https://openai.com/policies/row-terms-of-use/)と[利用に関するポリシー](https://openai.com/policies/usage-policies/)を読む。2026-12-31に確かめた範囲では、次が書かれている。

- 法律の許す範囲で、出力は利用者のものになる。
- 人が作ったと偽ることと、競合するモデルの開発に使うことを禁じている。

このプロジェクトは、規約が触れていない用途の可否を述べない。画像には `LicenseRef-OpenAI-Image-Output`（`LICENSES/`）を付ける。
