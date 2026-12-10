# OSAMU for Aozora Bunko

青空文庫の作品を読みやすくする Chrome 拡張機能です。（説明は [GitHub リポジトリの Description](https://github.com/ATOHSaaa/OSAMU-for-Aozora-Bunko) と `manifest.json` の `description` に一致しています。）

`https://www.aozora.gr.jp/` 配下のページを開いたとき、CSS だけを注入して本文の文字サイズ・行間・余白を調整します。

## リポジトリ・関連 URL

| URL | 状態（2026-12-10 時点の確認） |
| --- | --- |
| [https://github.com/ATOHSaaa/OSAMU-for-Aozora-Bunko](https://github.com/ATOHSaaa/OSAMU-for-Aozora-Bunko) | 公開（HTTP 200）。ソースの配布先 |
| [https://www.aozora.gr.jp/](https://www.aozora.gr.jp/) | 公開（HTTP 200）。拡張の適用対象サイト |
| [https://atohs.me](https://atohs.me) | 公開（HTTP 200）。作者サイト |
| Chrome ウェブストア（「OSAMU for Aozora Bunko」で検索） | **掲載なし**（ストア検索 API 相当の結果が 0 件） |
| GitHub Pages（`https://atohsaaa.github.io/OSAMU-for-Aozora-Bunko/`） | **未公開**（HTTP 404。GitHub API の Pages 取得も 404） |

リポジトリの `homepage` は未設定、`topics` は空、`releases` はありません。デモ用の別 URL はリポジトリ内からは確認できません。

## 主な機能

- 対象 URL: `https://www.aozora.gr.jp/*`（`manifest.json` の `content_scripts.matches`）
- 注入するスタイル: `mystyle.css`（JavaScript は含まない）
- 青空文庫の HTML 本文で使われる `.main_text` 要素向けに、次を適用します。
  - `font-size: 1.3em`
  - `letter-spacing: 0.05em`
  - `line-height: 2em`
  - 左右 `padding: 0 100px`

拡張の表示名は **OSAMU for Aozora Bunko**、バージョンは **1**、Manifest Version は **3** です。

`.main_text` を含む作品 HTML（例: `cards/.../files/...html`）では、当該クラスが存在することを 2026-12-10 にサンプルページで確認しました。一覧ページや `.main_text` のないページでは見た目は変わりません。

## 使い方

配布は **ソースからの手動インストール** のみです（ウェブストア公開なし）。

1. [リポジトリ](https://github.com/ATOHSaaa/OSAMU-for-Aozora-Bunko) をクローンまたは ZIP で取得し、`manifest.json` があるフォルダを用意する。
2. Google Chrome で `chrome://extensions` を開く（メニュー **設定** → **拡張機能** からでも可）。
3. **デベロッパーモード** をオンにする。
4. **パッケージ化されていない拡張機能を読み込む** で、上記フォルダを選ぶ。
5. 青空文庫の作品ページを開き、スタイルが反映されることを確認する。

`mystyle.css` や `manifest.json` を編集したあとは、拡張機能画面で **再読み込み** してからページを開き直してください。

## ローカルでの動かし方

`package.json` やビルド・テスト用スクリプトはありません。構成は次の 2 ファイルのみです。

| ファイル | 内容 |
| --- | --- |
| `manifest.json` | Manifest V3 の定義 |
| `mystyle.css` | コンテンツスクリプトで読み込む CSS |

```bash
git clone https://github.com/ATOHSaaa/OSAMU-for-Aozora-Bunko.git
cd OSAMU-for-Aozora-Bunko
# Chrome の「パッケージ化されていない拡張機能を読み込む」でこのディレクトリを指定
```

## 使っている技術

- [Chrome 拡張機能](https://developer.chrome.com/docs/extensions/)（Manifest V3）
- コンテンツスクリプト（CSS 注入のみ）
- CSS

## 作者

伊藤祥太（あとーす）

- Web: [https://atohs.me](https://atohs.me)
- X: [@atohsaaa](https://x.com/atohsaaa)
- GitHub: [@ATOHSaaa](https://github.com/ATOHSaaa)