# KANAN — Minecraft（GitHub Pages + Firebase 版）

GitHub Pagesで公開し、コメント掲示板は Firebase（無料枠）で全員に共有します。

## 1. GitHubで公開する
1. GitHubで新しいリポジトリを作成します（Public）。
2. `index.html` と画像（`1st1.jpeg`、`2nd1.jpeg`、`3final1.jpeg` など）を、リポジトリの直下にアップロードします。
3. Settings → Pages → Branch を `main` / `(root)` にして Save します。
4. 数分後、`https://ユーザー名.github.io/リポジトリ名/` で公開されます。

## 2. Firebaseを設定する（コメント共有用）
1. https://console.firebase.google.com でプロジェクトを作成します。
2. Build → **Firestore Database** → データベースを作成します（本番モードで開始）。
3. Build → **Authentication** → 始める → ログイン方法で **匿名** を有効にします。
4. Authentication → 設定 → 承認済みドメインに `ユーザー名.github.io` を追加します。
5. プロジェクトの設定 → 「アプリを追加」→ ウェブ（`</>`）を選び、表示される `apiKey` `authDomain` `projectId` `appId` を、`index.html` 内の `FIREBASE_CONFIG` に貼り付けます。
6. Firestore → ルール に、`firestore.rules` の中身をすべて貼り付けて「公開」します。
7. 変更した `index.html` をGitHubにアップロードし直します。

## 仕組みと注意点
- 訪問者は匿名ログインされ、誰でもコメントを読んで投稿できます。
- 編集と削除ができるのは、そのブラウザで投稿した本人だけです（ルールで制限）。ブラウザのデータを消すと、過去の自分のコメントは編集できなくなります。
- 管理者の削除は、Firebaseコンソールの Firestore から直接行います。
- `apiKey` は公開されても問題ない値です。守っているのはルールと承認済みドメインです。
- 設定前や接続失敗時は、そのブラウザ内だけに保存されるモードで動きます。
