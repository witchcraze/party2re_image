# party2re_image

[party2re](https://github.com/witchcraze/party2re) で使う画像を、アセットパックとして集めるリポジトリ。

## パック

| [lantern（夕暮れのランタン）](packs/lantern/README.md) | [sunflower（昼のひまわり）](packs/sunflower/README.md) |
| --- | --- |
| ![lanternのコンセプトイメージ](packs/lantern/concept.jpg) | ![sunflowerのコンセプトイメージ](packs/sunflower/concept.jpg) |
| 夕暮れの町の、温かいドット絵風 | 明るい昼の、太い輪郭の絵本風 |
| Nano Banana（Antigravity、Gemini API） | gpt-image（ChatGPTのdot、Codex） |
| [量産の手順 #7](https://github.com/witchcraze/party2re_image/issues/7) | [量産の手順 #12](https://github.com/witchcraze/party2re_image/issues/12) |

次の2つは、現代の高精細ドット絵。`dewdrop` は全画像を公開していて、`moonflower` は作り始めたところ。

| [dewdrop（朝のしずく）](packs/dewdrop/README.md) | [moonflower（月夜のよるがお）](packs/moonflower/README.md) |
| --- | --- |
| ![dewdropのコンセプトイメージ](packs/dewdrop/concept.jpg) | ![moonflowerのコンセプトイメージ](packs/moonflower/concept.jpg) |
| 日の出直後の町の、みずみずしい高精細ドット絵 | 月夜のゴシックな町の、妖しく優美な高精細ドット絵 |
| gpt-image（ChatGPTのdot、Codex） | gpt-image（ChatGPTのdot、Codex） |
| 量産の手順 [#60](https://github.com/witchcraze/party2re_image/issues/60) | 量産の手順 [#61](https://github.com/witchcraze/party2re_image/issues/61) |

これらとは別に、16pxの記号だけのパックがある。どれとも組み合わせて使える。

| [crest（紋章としるし）](packs/crest/README.md) |
| --- |
| ![crestのコンセプトイメージ](packs/crest/concept.jpg) |
| ギルドのマーク、部屋の状態、勲章 |
| SVG（Claude） |

公開したパックの名前とIDは変えない。party2reの管理者が、使うパックと優先順を選べる。

## 構成

```text
packs/<パックID>/
├── README.md      特徴、画風、作成経路、ライセンス、作者
├── pack.json      party2reに渡すパックの情報。画像の一覧とライセンスの全文は、組み立てるときに入る
├── records/       どう作ったかの記録（1回の追加につき1つ）
├── concept.jpg    画風の基準（コンセプトイメージ）
└── images/        採用した画像（<アセットID>.png など）。1つのIDに1枚
methods/           作り方の手引き。コンセプトから量産までの流れと、道具ごとの方法
LICENSES/          画像に付ける独自ライセンスの全文
```

ゲームで表示する大きさの2〜3倍を目安に縮小して置く。大きすぎる画像は、遊ぶ人の読み込みを遅くする。

置くのは、採用した画像、コンセプトイメージ、`pack.json`、文章だけ。採用しなかった候補や、制作に使ったスクリプトは置かない。

## 参加する

作り方は問わない。手描きでも、どの生成サービスでもよい。ただし、1つのパックには、作成経路、ライセンス、作者が同じ画像だけを入れる。どれかが違うなら、新しいパックを作る（[揃えるもの](methods/workflow.md#1つのパックで揃えるもの)）。パックは1枚からでもよく、足りない画像は、party2reが別のパックか代替画像で補う。

1. [必要な画像の一覧と形式](https://github.com/witchcraze/party2re/tree/main/docs/assets)から、作るアセットIDを選ぶ。
2. 今あるパックに加えるか、新しいパックにするかを決める。パックの `README.md` と `concept.jpg` を見て、画風を合わせる。作り方に迷ったら、[全体の流れ](methods/workflow.md)、[題材の手引き](methods/subjects.md)、[道具ごとの方法](methods/README.md)を見る。
3. 画像を `images/`、作り方を `records/` に置いて、Pull Requestを送る。画像は1つのアセットIDにつき1枚。人物は160px、敵は320pxの正方形で、背景が透けたPNGにする。場所の背景は横長（16:9など）のJPEGにする。

1つのPull Requestで画像を加えるパックは1つだけにする（[パックの分け方](methods/workflow.md#複数のパックを並行して作る)）。

## 守ること

- 原典のParty2の画像を、素材にも参照画像にも使わない。既存の作品、作者、会社、キャラクターに似せず、その名前を指示文に入れない。
- 公開と再配布ができる画像だけを置く。使うサービスの規約は自分で確かめる。
- 生成物から、来歴の情報や電子透かしを取り除く目的の加工をしない。
