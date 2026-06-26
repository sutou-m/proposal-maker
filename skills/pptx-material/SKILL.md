---
name: pptx-material
description: 提案資料をパワポ形式で出力するとき（PowerPointで編集できる .pptx を作るとき）に使う。python-pptx でネイティブな .pptx を生成する。
---

資料を「PowerPointで編集できる .pptx」で出力するときは、次に従う。

> 🛑 **生成前の確認**：`material-design` でまとめてOK済みの「■ デザイン方針」があることを前提にする。無ければ生成せず、`material-design` でデザイン方針を決めてユーザーのOKを得てから生成する。

## 生成方法（python-pptx）
1. `python-pptx` が使えるか確認。なければ案内・実行: `python3 -m pip install python-pptx`。
2. 計画した各スライドの内容をもとに python-pptx を使う Python スクリプトを書き、実行して `.pptx` を生成する。
3. 文字は**画像化せず**、タイトル/本文のプレースホルダ・テキストボックスに入れる（編集可能にするため）。
4. 日本語フォント（例 `Meiryo` / `Yu Gothic`）を指定。タイトル＋本文の階層を保つ。
5. **`material-design` でまとめた「■ デザイン方針」を反映**（配色→図形・タイトルの色、トーン→余白や文字量、ロゴ→指定があれば各スライドに配置）。
6. 見出しは「■」で始める。箇条書きは「・」を使う。
7. 生成後、`.pptx` の保存場所を伝える。

## 最小スケルトン（内容に合わせて拡張）
```python
from pptx import Presentation
prs = Presentation()
s = prs.slides.add_slide(prs.slide_layouts[0])      # 表紙
s.shapes.title.text = "タイトル"
s.placeholders[1].text = "サブタイトル"
s = prs.slides.add_slide(prs.slide_layouts[1])      # 本文（箇条書き）
s.shapes.title.text = "見出し"
tf = s.placeholders[1].text_frame
tf.text = "ポイント1"
tf.add_paragraph().text = "ポイント2"
prs.save("output.pptx")
```
※ 上は最小例。日本語フォント（Meiryo / Yu Gothic）は本文の指示どおり、各段落の `run.font.name` に設定して拡張する。

## このスキルでも必ず守ること
- まず結論から書く（理由はそのあと）
- 読み手は忙しい前提で、長くしすぎない
- あいまいな点は勝手に決めず、先に質問する
- です・ます調。丁寧だが、かしこまりすぎない
- 根拠のない数字や実績を作らない
- カタカナの専門用語を多用しない。使う場合はやさしい言い換えを添える
- 1文を長くしすぎない
- 用語の言い換え：ソリューション → 解決策、アジェンダ → 進め方、弊社 → 当社
- 見出しは「■」で始める。箇条書きは「・」を使う
- 扱う商材は法人向けのITサービス。価格は税抜きで書く
