# 作業の規則

- [README.md](README.md) の「守ること」に従う。
- 置くのは、採用した画像、コンセプトイメージ、`pack.json`、文章だけ。採用しなかった候補、指示ファイル、スクリプトをコミットしない。
- 一覧、寸法、パックの形式は、party2reの `docs/assets/` と `docs/architecture/browser-client.md` が決める。ここに写さない。
- 画像を加えたら、同じコミットでパックの `records/` に、日付、作り方、道具とモデル、参照した画像、指示文、選んだ理由、ライセンスを残す。
- **1つのパックに、作成経路、ライセンス、作者の違う画像を混ぜない。** 3つはパックの `README.md` に書き、1つでも違う画像は、1枚でも別のパックにする。何を同じとみなすかは [methods/workflow.md](methods/workflow.md#1つのパックで揃えるもの) が決める。
- 1つのPull Requestで画像を変えるパックは1つだけ。題は `images(<パックID>): ` で始め、ほかのパックのファイル、Issue、Pull Requestに触れない。分け方は [methods/workflow.md](methods/workflow.md#複数のパックを並行して作る) に従う。
- `pack.json` の `version` は、公開するときだけ所有者が上げる。画像のPull Requestで変えない（[版と公開](methods/workflow.md#版と公開)）。
- できた画像が有名な作品のキャラクターに酷似していたら、作り直しを勧める。線引きは難しいので、厳密には求めない（[似ているとき](methods/workflow.md#有名な作品に似ているとき)）。
- 画像を採用するのは人。確認なしに、採用した画像を上書きしない。
- 生成の上限に当たったら、回復まで呼ばない。別のアカウントなどで上限を避けない。
- ライセンスは、Nano Bananaで作った画像は `LicenseRef-Nano-Banana-Output`、OpenAIの画像モデルで作った画像は `LicenseRef-OpenAI-Image-Output` とし、規約が触れていない用途の可否は書かない。
