# Instagram NFC Redirect

NFCタグから開いたURLをクッションページにして、Instagramアプリ内の指定IDを即時で開くための静的サイトです。

## 仕組み

- 訪問直後に各ページのInstagram IDへ `instagram://user?username=...` で開きます。
- OSやブラウザが自動起動を止めた場合だけ、手動の「Instagramアプリで開く」ボタンを表示します。
- Androidの手動ボタンでは、Chrome向けに `intent:` 形式でInstagramアプリを指定します。
- アプリがない人向けに `https://www.instagram.com/.../` のWebリンクも用意しています。
- 計測タグ、外部CSS、外部JavaScript、画像は使っていません。

## 公開URL

- `@sushi_dizasta`: `https://q6v6wr9jxp-wq.github.io/instagram-nfc-redirect/`
- `@mfnstargurl`: `https://q6v6wr9jxp-wq.github.io/instagram-nfc-redirect/mfnstargurl/`

## おすすめホスト

速さと無料枠を優先するなら Cloudflare Pages がおすすめです。静的ファイルをグローバルエッジに置けて、このサイトはビルド不要です。

### Cloudflare Pages

1. Cloudflare Pagesで新規プロジェクトを作成します。
2. `instagram-nfc-redirect` フォルダをそのままアップロードします。
3. Build command は空欄、Build output directory は `/` またはアップロード方式のデフォルトにします。
4. 発行された `https://xxxx.pages.dev/` をNFCタグに書き込みます。

### GitHub Pages

1. GitHubに新規リポジトリを作ります。
2. このフォルダ内の `index.html` をリポジトリ直下に置きます。
3. Settings > Pages で main branch / root を公開元にします。
4. 発行された `https://ユーザー名.github.io/リポジトリ名/` をNFCタグに書き込みます。

## 注意

ブラウザ側の仕様で、ページ読み込みだけの自動アプリ起動は100%保証できません。特にAndroid ChromeはJavaScriptタイマーやユーザー操作なしのアプリ起動を制限する場合があります。そのため、即時起動に失敗したときだけユーザー操作のボタンを出す構成にしています。

ローカルで見た目だけ確認したい場合は、URLの末尾に `?manual=1` を付けると自動起動を止めてボタンを表示できます。
