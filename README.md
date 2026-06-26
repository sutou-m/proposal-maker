# proposal-maker

営業の提案資料づくりを、ヒアリングから構成・清書までまとめて手伝ってくれる Claude Code プラグインです。

作者: FujiLABO

---

## コマンド一覧

| コマンド | 説明 |
|----------|------|
| `/proposal-maker:hearing <会社名>` | お客様情報をヒアリングしてメモにまとめる |
| `/proposal-maker:draft <タイトル>` | ヒアリングメモをもとに提案資料の下書きを生成する |

## スキル一覧（自動で使われます）

| スキル | 効く場面 |
|--------|----------|
| `slide-structure` | スライドや提案資料の構成・骨子を考えるとき |
| `review-checklist` | 資料が完成したあと、提出前の最終チェックをするとき |
| `material-design` | 資料を生成する前にデザイン方針を確認するとき |
| `html-material` | 資料をHTML形式で出力するとき |
| `pptx-material` | 資料をパワポ形式で出力するとき |

## サポートする出力形式

- **HTML**（.html）：ブラウザでそのまま開けるWebページ形式
- **パワポ**（.pptx）：PowerPointで開いて編集できる形式
- 両方の形式に対応しています。`/proposal-maker:draft` 実行時に選べます。

---

## インストール（GitHub から）

1. このフォルダ（`proposal-maker/`）を GitHub リポジトリとして公開します。
   ```
   git init && git add -A && git commit -m "init"
   git branch -M main && git remote add origin <あなたのリポジトリURL>
   git push -u origin main
   ```
2. Claude Code で次を実行します（`<GitHubユーザー名>/<リポジトリ名>` は自分のものに置きかえ）：
   ```
   /plugin marketplace add <GitHubユーザー名>/<リポジトリ名>
   /plugin install proposal-maker@proposal-maker-marketplace
   ```

---

## 成果物の開き方

- **HTML ファイル（.html）**：ファイルをダブルクリックするとブラウザで表示されます。
  - 開けないときは右クリック→「プログラムから開く」→ブラウザを選んでください。
  - Windows の場合、拡張子が表示されていない場合は「フォルダーオプション」で表示を有効にしてください。
- **パワポ ファイル（.pptx）**：PowerPoint または Keynote でお開きください。
  - Mac は Finder から、Windows はエクスプローラーからダブルクリックで開けます。

---

## 免責事項

この資料は下書きです。金額・実績・日付・固有名詞・引用などは、対外提出の前に必ず人が事実確認してください。最終的な内容の責任は利用者にあります。

## 配布時の注意

プラグインのインストールは、中身（commands/skills の処理や Python 実行）を確認したうえで、作った本人や信頼できる人のものだけにしてください。
