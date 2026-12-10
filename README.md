# tono3679-creator.github.io

ポートフォリオサイト（YU Portfolio）です。Vercel（プロジェクト portfolio）で公開しています。

公開URL: https://dxwork.vercel.app/

ビルド不要の静的サイトです。ファイルを編集して `main` に push すると反映されます。

| パス | 内容 |
| --- | --- |
| `index.html` | トップページ（ファーストビュー・制作実績・自己紹介・お問い合わせ） |
| `works/<作品>/index.html` | 作品ごとの詳細ページ（delivery-manager / reserveflow / kensetsu-dx-manager / flowdesk / invoice-manager / gas-billing-system / stockflow / docflow） |
| `assets/css/style.css` | 全ページ共通のスタイル |
| `images/` | 作品のスクリーンショットと OGP 画像（`og.jpg`） |
| `404.html` / `sitemap.xml` / `robots.txt` / `favicon.svg` | その他 |

作品を追加するときは、`works/` に詳細ページを1つ作り、トップページの「制作実績」と `sitemap.xml` に追記してください。

旧 URL（GitHub Pages: tono3679-creator.github.io）は各ページ先頭の小さなスクリプトで dxwork.vercel.app の同じページへ転送しています（GitHub Pages 側で開いたときだけ動きます）。
