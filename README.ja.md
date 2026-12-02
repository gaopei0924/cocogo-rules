# Cocogo

対訳リーダー。原文の下に訳文を一行ずつ。洋書一冊を最後まで読み通せます。

ウェブページ、選択テキスト、動画字幕に対応。OpenAI・Claude・Gemini・DeepL などのキーをご自身で設定できます。

**プライバシーポリシー：** [gaopei0924.github.io/cocogo-rules/privacy.html](https://gaopei0924.github.io/cocogo-rules/privacy.html)

---

## このリポジトリについて

Cocogo の**公開アセット**を置いています。拡張機能が実行時に取得します。

| ファイル | 用途 |
| --- | --- |
| `cocogo-rules_v2.json` | サイト対応ルール（安定版） |
| `cocogo-rules-on_v2.json` | サイト対応ルール（翻訳を既定でオン） |
| `cocogo-rules-off_v2.json` | サイト対応ルール（翻訳を既定でオフ） |
| `version.txt` | 更新確認用のバージョン情報 |
| `README*.md` | 拡張機能の「情報」ページに表示される内容 |

---

## サイト対応ルール

サイトごとにレイアウトは大きく異なります。対応ルールは、**本文がどの要素にあるか**、そして**触れてはいけない領域**（ナビゲーション、ボタン、コードブロック）を Cocogo に伝えます。

ルールは購読方式で配信されるため、拡張機能を再インストールせずに更新されます。

### 不具合の報告

訳文の位置がずれる、段落が飛ばされる、メニューまで翻訳される — そうした場合は URL とスクリーンショットを添えて[イシューを作成](https://github.com/gaopei0924/cocogo-rules/issues/new)してください。

### 安全性について

ここのルールファイルは**セレクターとスタイルだけで、コードは一切含みません**。Cocogo はリモートの購読ルールを読み込む際にも、実行可能なスクリプト項目（`injectJs`、`transStartHook`、`transEndHook`）を除去してから使用します。さらにバージョン 2.1.0 以降は、利用者自身が入力したルールも含め、ルール内のコードを一切実行しません。

つまり、仮にこのルール配信元が侵害されたとしても、閲覧中のページでコードが実行されることはありません。

---

## ライセンス

### Cocogo 拡張機能本体

Cocogo は **GNU General Public License v3.0（GPL-3.0-only）** の下で提供されます。

Cocogo は **[KISS Translator](https://github.com/fishjar/kiss-translator)**（作者: **Gabe**、同じく GPL-3.0）の二次的著作物です。原著作権表示は GPL-3.0 第 4 条の要求に従い、本プロジェクトの `LICENSE` および `NOTICE` に完全な形で保持されています。

GPL-3.0 第 6 条により、Cocogo を受け取った方は対応する完全なソースコードを取得する権利を有します。

> **ソースコード**: [github.com/gaopei0924/cocogo](https://github.com/gaopei0924/cocogo)。Chrome ウェブストア版の各バージョンには対応するタグがあります（例：2.1.0 は `cocogo-v2.1.0`）。

### サイト対応ルール

本リポジトリの `cocogo-rules*.json` は、**MIT License** で公開されている **[kiss-rules](https://github.com/fishjar/kiss-rules)**（作者: Gabe）を基にしています。ここに感謝を記します。

### 無保証について

本プログラムは「現状のまま」提供され、商品性や特定目的への適合性を含む一切の保証を伴いません。品質および性能に関する危険はすべて利用者が負うものとします。詳細は GPL-3.0 第 15 条および第 16 条をご覧ください。
