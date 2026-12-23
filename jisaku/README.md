# 自作ミニシステム

業務用の小さなHTMLツールをまとめたリポジトリです。`jisaku/index.html` がポータル（トップページ）で、各ツールは `jisaku/tools/` に1ファイルずつ置いています。

| ツール | ファイル |
|---|---|
| 仕事ボード（URLはこれまでどおりリポジトリ直下） | `index.html`（ルート） |
| PDF結合・分割・削除・並替え | `jisaku/tools/pdf-tool.html` |
| 名刺 A4 10面 印刷 | `jisaku/tools/meishi-print.html` |
| 有給管理（データはブラウザ内に保存。休暇の記録はリポジトリに入れない） | `jisaku/tools/yukyu-kanri.html` |

## ツールの追加方法
1. `jisaku/tools/` に単体HTMLファイルを置く
2. `index.html` の `.grid` にカード（`<a class="card">…</a>`）を1つ追加する

## 公開
仕事ボードと同じ GitHub Pages 上の `/jisaku/` で公開されます。
