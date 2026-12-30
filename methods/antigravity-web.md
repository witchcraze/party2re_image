# Antigravity（Web版）+ Nano Banana 3

Web版のAntigravityに頼み、`generate_image` で描かせる。画像を多く作るときは、まずこの方法を使う。

## 必要なもの

- Antigravityを使えるGoogleアカウント。料金プランと上限は変わるため、[公式の説明](https://antigravity.google/docs/plans/)を見る。
- Pull Requestまで任せるなら、GitHubのリポジトリに書き込める権限。

## 手順

1. 1枚に1つのアセットIDを頼む。人物や敵は縦横比 `1:1`、場所の背景は `16:9` にする。
2. 透過が要る絵は、指示文の最初に `Use Nano Banana 3 to create a PNG with a transparent background.`、終わりに `An isolated subject on a transparent background, with no shadow, ground or glow.` と書く。
3. 画風を揃えるため、パックの `concept.jpg` を参照画像にし、パックの `README.md` にある画風の文を付ける。
4. 中身で調べたファイルの形式、寸法、四隅の透明度を報告させる。
5. パックの大きさに縮小させる。寸法を指定する項目はなく、1024pxのままでは1枚が1MBを超える。

## 確かめたこと

2026-12-30に、参照画像なしで人物以外の1体を1枚作った。

- 1024×1024、RGBAのPNGになった。四隅の透明度は0で、背景の67%が完全に透けた。半透明は縁の0.6%だけ。
- 1枚は約1.2MB。320pxに縮小すると約36KBになり、透過も輪郭も保たれた。
- 市松模様は描かれなかった。
- 題材の外に、ごく薄い点が171ピクセル残った。
- 「中央に置く」と頼むと、下に約2割の余白ができた。足を下の端に揃えたい絵は、そう書く。

参照画像を付けた場合、Pull Requestまで任せることは、まだ試していない。

**上限**: 公式の数値は見つかっていない。`agy` が上限に達していた時間にWeb版では1枚作れ、そのあとWeb版も上限になった。枠が `agy` と共通かどうかは分からない。寸法は指定できず、縮小は作った後の作業なので、小さくしても作れる枚数は増えない。

## 規約

[agy + Nano Banana](agy-nano-banana.md#規約)と同じ。
