# OSAMU for Aozora Bunko

青空文庫（[https://www.aozora.gr.jp/](https://www.aozora.gr.jp/)）のページで本文の見た目を調整し、読みやすくする Google Chrome 向けの拡張機能です。

## 主な機能

`https://www.aozora.gr.jp/*` にアクセスしたとき、コンテンツスクリプト経由で CSS（`mystyle.css`）を注入します。青空文庫サイト上の `.main_text` 要素に対して、次のスタイルを適用します。

- 文字サイズを大きくする（`font-size: 1.3em`）
- 字間・行間を広げる（`letter-spacing: 0.05em`、`line-height: 2em`）
- 左右に余白を取る（`padding: 0 100px`）

拡張機能の名前・説明は `manifest.json` のとおりです（名称: OSAMU for Aozora Bunko / 説明: 青空文庫を読みやすくします）。バージョンは `1`、Manifest Version は `3` です。

## 使い方

1. このリポジトリをダウンロードするか、クローンしてフォルダを用意します。
2. Chrome で **設定** → **拡張機能**（「その他のツール」経由でも可）を開きます。
3. **デベロッパーモード** をオンにします。
4. **パッケージ化されていない拡張機能を読み込む** を選び、リポジトリのルートフォルダ（`manifest.json` があるディレクトリ）を指定します。
5. ブラウザで青空文庫の作品ページ（`www.aozora.gr.jp` 配下）を開くと、上記スタイルが反映されます。

本リポジトリ内に Chrome ウェブストアへのリンクや自動更新の設定はありません。配布方法は上記の「パッケージ化されていない拡張機能」による手動読み込みのみ確認できます。

## ローカルでの動かし方

ビルド用の `package.json` やスクリプトは含まれていません。次のファイルだけで構成されています。

| ファイル | 役割 |
| -------- | ---- |
| `manifest.json` | 拡張機能の定義（コンテンツスクリプトの対象 URL と CSS の指定） |
| `mystyle.css` | 青空文庫ページに注入するスタイル |

手順は「使い方」と同じです。変更を試す場合は `mystyle.css` や `manifest.json` を編集したあと、Chrome の拡張機能画面で該当拡張の **再読み込み** を行い、青空文庫のページを開き直してください。

```bash
git clone https://github.com/ATOHSaaa/OSAMU-for-Aozora-Bunko.git
cd OSAMU-for-Aozora-Bunko
# 以降は Chrome の「パッケージ化されていない拡張機能を読み込む」でこのディレクトリを指定
```

## 使っている技術

- [Chrome 拡張機能](https://developer.chrome.com/docs/extensions/)（Manifest V3）
- コンテンツスクリプト（CSS のみ注入；JavaScript ファイルは含まれない）
- CSS

## 作者

伊藤祥太（あとーす）

- Web: [https://atohs.me](https://atohs.me)
- X: [@atohsaaa](https://x.com/atohsaaa)