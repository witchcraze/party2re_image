# ChatGPTのdot、Codex + gpt-image

ChatGPTのdotかCodexに頼み、付属の画像生成で描かせる。APIキーは要らず、ChatGPTの有料プランで使える。モデルは[Codexの公式の説明](https://learn.chatgpt.com/docs/image-generation)では `gpt-image-2`。道具の応答は版を示さない。

量産は、Issueの手順を読ませ、Pull Requestまで任せる。**主に使うのはdot。**

2026-12-31に、同じ題材（戦士、ナイトバット）を、手元のCodex CLI、dot、Codex Cloudで1枚ずつ作って比べた。画風、輪郭、40pxでの見分けやすさはほぼ同じで、どれも1254×1254の透過PNGだった。

## 必要なもの

- ChatGPTの有料プラン。[無料プランでは使えず、画像を作ると枠の減りが平均3〜5倍速くなる](https://learn.chatgpt.com/docs/pricing)。
- 任せる場合は、リポジトリを読み、ブランチをpushし、Pull Requestを出せるGitHubの権限。

## dotに任せる

[dot](https://learn.chatgpt.com/docs/dots)は、自分のクラウドPCを持ち、決まった時刻の作業を続けられる。

- **枠**: 公式の説明では、Proなどの[dotとの会話は使用量の上限に数えず、dotがChatGPTやCodexで始めた作業は数える](https://learn.chatgpt.com/docs/dots#access)。画像は、dot自身に作らせる。
- **GitHub**: dotのクラウドPCは、初めは `gh` にログインしていない。このリポジトリだけに絞った、期限付きのFine-grained tokenを使う。権限は、ContentsとPull requestsの読み書きだけにする。
- トークンは会話に書かず、クラウドPCの操作を引き取って（Take over）、自分で端末に入力する。

```sh
read -rs T && printf '%s' "$T" | gh auth login --hostname github.com --git-protocol https --with-token; unset T
gh auth setup-git
```

1行目を実行してからトークンを貼り、Enterを押す。画面には何も出ない。

クラウドPCからpushし、Pull Requestまで通すことは、まだ試していない。

## webの定期実行とCodex Cloud

| 動かし方 | GitHubの認証 |
| --- | --- |
| Codex Cloudの作業（チャットやdotから始める） | 渡される。`git push` には `git config --local credential.https://github.com.helper '!gh auth git-credential'` が要りそう |
| webの「Scheduled」 | 渡されない。Codex Cloudの環境も選べない（[要望](https://github.com/openai/codex/issues/47660)） |

webの「Scheduled」は使わない。GitHubのプラグインでは、[画像を文字に直して渡す必要がある](https://github.com/openai/codex/issues/45448)。

## 手元のCodex CLIに任せる

2026-12-31に、Linux、Codex CLI 0.180.0 で確かめた。リポジトリの複製の中で、次のように呼ぶ。`.git` への書き込みとネットワークは、初めは許されていないので、明示する。

```sh
codex exec -s workspace-write -c sandbox_workspace_write.network_access=true --add-dir "$PWD/.git" "<Issueの「頼み方」の文>"
```

6枚までと頼むと、約6分で、ブランチ、記録、Pull Requestまで手順どおりにできた。形の崩れた1枚は、自分で見つけて外した。

**定期実行と手元の実行を同時に動かさない。** 同じIDの画像を二重に作る。

## 1枚ずつ作る

画風を決めるときや、1枚だけ試すときに使う。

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

コンセプトを含めて17枚を作り、生成の失敗はなかった。

- **時間**: 1枚約1分。6枚を同時に頼んでも約1分で、すべて成功した。
- **出力**: 人物と敵は1254×1254、背景は1672×941のPNG。元の大きさは1MBほど。
- **透過**: 人物と敵の6枚は、どれも背景が完全に透けた。題材の内側は、透明度が253〜254になる。見た目には分からない。
- **容量**: 縮小すると、人物は29〜39KB、敵は64〜107KB。
- **向き**: `It faces left.` だけでは、正面に近くなりやすい。頭と体を画面の左へ向ける、と具体的に書く。
- **余白**: 余白を指定しないと、足の輪郭が下の端にかかった。指定すると収まった。横に広い題材は中央に置かれ、下に約13%空くので、透明な余白の中で下へ動かす。
- **背景**: 明るさは、色を具体的に書くとよく従う。暗い石板の色と書くと夜のようになり、「コンセプトと同じ暖かい昼の光」と書くと画風に合った。線は「太い輪郭の代わりに、隣の色より少し濃い細い線」と書くと細くなった。
- **来歴の情報**: 元の画像にはC2PAが付き、`gpt-image` と書かれている。縮小すると残らない。
- **上限**: 1回に何枚作れるかは、まだ分からない。上限になったら、回復まで呼ばない。

## 規約

使う前に、[利用規約](https://openai.com/policies/row-terms-of-use/)と[利用に関するポリシー](https://openai.com/policies/usage-policies/)を読む。2026-12-31に確かめた範囲では、次が書かれている。

- 法律の許す範囲で、出力は利用者のものになる。
- 人が作ったと偽ることと、競合するモデルの開発に使うことを禁じている。

このプロジェクトは、規約が触れていない用途の可否を述べない。画像には `LicenseRef-OpenAI-Image-Output`（`LICENSES/`）を付ける。
