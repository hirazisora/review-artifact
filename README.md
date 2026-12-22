# review-artifact

Claude が作った画像・PDF・動画などを [Claude の Artifact](https://claude.ai) でレビューするための、Claude Code 用スキルです。

レビューしたい場所をドラッグで囲んでコメントを書くと、Claude がそのコメントを Artifact から直接読んで修正します。スクリーンショットに書き込んだり、「右上のあれ」と文章で説明したりする必要はありません。

![PC の画面。左に成果物の一覧、中央にレビュー対象、右にコメント](docs/desktop.jpg)

## できること

- **範囲を囲んでコメント**: 枠はあとから移動・リサイズできます。
- **画像、PDF、スライド、動画に対応**: PDF とスライドは、Claude がページごとの画像に変換して入れます。動画はコマ送りができ、コメントに時刻とフレーム番号が付きます。
- **バージョン管理**: 一覧には成果物ごとに最新版だけが並び、過去のバージョンはセレクトで切り替えられます。
- **Claude に送る**: ボタンを押すと、未対応のコメントを Artifact を作ったセッションへ送ります。
- **スマホ対応**: ピンチで拡大・縮小でき、入力欄はキーボードと重ならない位置に出ます。

<img src="docs/mobile.jpg" alt="スマホの画面。上部に入力欄、その下に囲んだ範囲" width="280">

## 動作条件

- Claude Code
- Artifact を操作する MCP サーバー `claude-artifacts` が使えること（`mcp__claude-artifacts__publish_files` などのツール）

Claude デスクトップアプリ（Windows）の Claude Code で作成・使用しています。ほかの環境では確認していません。

## インストール

スキル用のフォルダにクローンします。

macOS / Linux:

```sh
git clone https://github.com/hirazisora/review-artifact.git ~/.claude/skills/review-artifact
```

Windows（PowerShell）:

```powershell
git clone https://github.com/hirazisora/review-artifact.git "$HOME\.claude\skills\review-artifact"
```

## 使い方

Claude に次のように頼みます。

1. 「この画像をレビューできる Artifact を作って」
2. 届いた URL を開き、気になる場所を囲んでコメントを書く
3. 「Claudeに送る」を押すか、Claude に「コメントした」と伝える
4. 「直したものをレビュー Artifact に追加して」

作られた Artifact は、共有しないかぎり本人だけが見られます。

## 制限

- 1ファイル 32MB まで、1回の更新で合計 64MB まで。大きな動画は、軽くしたものや区間の切り出しを使います。
- 「Claudeに送る」の届き先は、その Artifact を作ったセッションです。環境によっては届きません。届かないときも、「コメントした」と伝えれば Claude がコメントを読めます。
- 画面の文言と手順書は日本語です。

## ファイル構成

| ファイル | 内容 |
|---|---|
| `SKILL.md` | Claude が読む手順書 |
| `assets/index.html` | レビューページのテンプレート |
| `assets/items.json` | レビュー対象を書くファイルの記入例 |

## ライセンス

[MIT](LICENSE)
