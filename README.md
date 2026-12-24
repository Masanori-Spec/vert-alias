# VertAlias | 同じ横字形、違う縦用字形

[配布ZIPをダウンロード](./VertAlias-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 計算・比較（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

横組では複数のコードポイントに同じマークを使うアイコン字体。縦組では一方を縦線、別の一方を二本線、もう一方は元の横線にしたい。共有グリフへのvert単置換だけでは別々に動きません。

VertAliasは、単純静的TrueTypeの既存cmap別名を、指定した縦用置換ごとに最少の共通グリフ複製で分け、次にcmap再割当数を最少化します。固定したコードポイントの元グリフIDを保持。元グリフの単純輪郭と横・縦メトリクスを同一値で複製し、新しいvert用GSUBを付けた別TTFを書き出します。

## 見本
実FreeType/RAQM表示（配布ZIP内: `examples/gallery/native-proof.pdf`） · 確認表（配布ZIP内: `examples/gallery/review.html`） · 完成TTF（配布ZIP内: `examples/gallery/after.ttf`）

架空のPUAマーク13個。E000/E001/E005は縦線、E002は二本線、E003/E004は横線、E010/E011は矢印、E012は菱形を維持。元の文字割当E003を固定すると3複製・5再割当。固定なし（配布ZIP内: `examples/unlocked/review.html`）では3複製・4再割当。固定衝突（配布ZIP内: `examples/hold/review.html`）ではE000とE003が同じBarなのに縦指定が違い、両方を固定するため不可。TTFは生成せず理由を出します。

**重要な実測：** 横の輪郭・横/縦メトリクス・HarfBuzzの成形位置は保持されましたが、元フォントと新フォントのRAQM/FreeType実画素は全て同一ではありません。56pxの検証で代替参照用E100/E101/E102の横マスク計391画素、縦参照比較1113画素に差がありました。出力フォント内の指定縦字形の比較は156,000画素完全一致。幾何・メトリクス保持とラスタ同一性は区別し、全文字のピクセル不変を保証しません。描画差の原因は確定していません。

## 使う
Python 3.10以上、fontTools（4.61.1検証）。Windowsは python3 を py -3 に置き換え。新規出力先へ。
```sh
python3 vertalias.py examples/gallery.json my_result
```
plan.json、概要SVG/HTML、成功の場合のみafter.ttf。0成功、2固定矛盾により不可、1入力/出力エラー。元TTFは変更しません。

入力例（配布ZIP内: `examples/gallery.json`）：base は同じフォルダの単純TTF basename（1MB以下）。desired は4桁大文字16進BMPコードポイント→既存代替グリフ名（null、または元グリフ自身なら縦置換なし）。未指定文字も元輪郭と送りを維持する縦置換なしとして扱う。locked_cmap は元cmapを維持するコードポイントのリスト。元グリフを保持する群はロックを優先、他は最大群（同数なら最小コードポイント順）。

## 対象範囲
128グリフ以内、256 BMPマップ以内、単純・ヒントなしglyf、hmtx/vmtxあり、post format2、同じUnicode cmap format4/12のみ。固定の必要12テーブルを持つ静的TTF、既存GSUB/GPOS・複合字形・ヒント・可変・カラー・追加テーブルは未対応。例はオリジナル合成のPUA幾何マークで、実際の日本語字体を複写していません。縦用実字のデザイン、vrt2、文字の回転規則、別のシェーピングエンジン・任意レイアウト・全サイズのラスタ不変を保証しません。元のfamily名を保持するため同じ名前の両フォントを同時にインストールせず、ファイルから試してください。自分が編集を許可された字体で利用し、実制作環境で試してください。
