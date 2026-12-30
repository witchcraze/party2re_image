# party2re_image

[party2re](https://github.com/witchcraze/party2re) で使う画像を、アセットパックとして集めるリポジトリ。

```text
packs/<パックID>/
├── README.md      特徴、画風、ライセンス
├── records/       どう作ったかの記録（1回の追加につき1つ）
├── concept.jpg    画風の基準（コンセプトイメージ）
└── images/        採用した画像（<アセットID>.jpg など）。加工せずに置く
methods/           作り方の手引き。コンセプトから量産までの流れと、道具ごとの方法
LICENSES/          画像に付ける独自ライセンスの全文
```

置くのは、採用した画像、コンセプトイメージ、文章だけ。画像は作ったままの形で置き、背景の透過や寸法合わせは、party2reの[組み立てコマンド](https://github.com/witchcraze/party2re/issues/5015)に任せる。採用しなかった候補や、制作に使ったスクリプトは置かない。

## 参加する

作り方は問わない。手描きでも、どの生成サービスでも、1枚からでもよい。足りない画像は、party2reが別のパックか代替画像で補う。新しい画風のパックも歓迎する。

1. [必要な画像の一覧と形式](https://github.com/witchcraze/party2re/tree/main/docs/assets)から、作るアセットIDを選ぶ。
2. パックの `README.md` と `concept.jpg` を見て、画風を合わせる。作り方に迷ったら、[全体の流れ](methods/workflow.md)と[道具ごとの方法](methods/README.md)を見る。
3. 画像を `images/`、作り方を `records/` に置いて、Pull Requestを送る。人物や敵は、1枚に1体、背景を透過するか、マゼンタ `#FF00FF` 一色にする。

lanternの画像は、[#7](https://github.com/witchcraze/party2re_image/issues/7) の手順で少しずつ増やしている。

## 守ること

- 原典のParty2の画像を、素材にも参照画像にも使わない。既存の作品、作者、会社、キャラクターに似せず、その名前を指示文に入れない。
- 公開と再配布ができる画像だけを置く。使うサービスの規約は自分で確かめる。
- 生成物から、来歴の情報や電子透かしを取り除く目的の加工をしない。
