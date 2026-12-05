# studio-pages

studio（自分の YouTube チャンネルに動画を上げる個人用のツール。リポジトリは非公開の `s-kuma-11/studio`）の、Google OAuth の同意画面に載せるホームページとプライバシーポリシー。GitHub Pages で出す。

## 開発

- ビルドなしの素の HTML と CSS。`index.html`（ホームページ）・`privacy.html`（プライバシーポリシー）・`style.css`
- GitHub Pages は main の直下から出す。URL は `https://s-kuma-11.github.io/studio-pages/` と `https://s-kuma-11.github.io/studio-pages/privacy.html`
- この 2 つの URL は Google Cloud の同意画面（Google Auth Platform のブランディング）に登録してある。ファイル名を変えたり消したりすると同意画面が条件を満たさなくなるので、変えるときは同意画面の URL も合わせて直す
- ページに特定のチャンネルの名前や個人のメールを書かない（チャンネルが増えてもそのまま使えるように。連絡先はこのリポジトリの GitHub Issues）
- プライバシーポリシーの中身は、studio の `src/youtube/` の実際の動き（権限・資格情報の置き場・送る先）と食い違わないようにする

## 外部 AI レビュー方針

人向けの静的なページだけのリポジトリなので、Codex のレビューは頼まない。
