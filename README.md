# 育成ボード（GitHub Pages + Firebase）

画面はGitHub Pages、ログインとデータ保存はFirebaseを使います。
**このリポジトリに、評価データ・メンバー名・`初期データ.json` は置かないでください。**

## 1. Firebaseの準備（https://console.firebase.google.com）
1. プロジェクトを作成する。
2. 「Authentication」→「ログイン方法」で「メール／パスワード」を有効にする。
3. 「Authentication」→「ユーザー」→「ユーザーを追加」で、使う人を登録する。
4. 「Firestore Database」→ データベースを作成（本番環境モード、ロケーションは asia-northeast1）。
5. 「ルール」に `firestore.rules` の内容をすべて貼り付けて「公開」。
6. 「データ」で `allowed` コレクションを作り、**ドキュメントIDに使う人のユーザーUID**を入れる（中身は `name` などの項目1つでよい）。人数分くり返す。
7. 「プロジェクトの設定」→「マイアプリ」でウェブアプリを追加し、表示された値を `firebase-config.js` に貼り付ける。

## 2. GitHubで公開
1. リポジトリを作成し、このフォルダの4ファイルをアップロードする。
2. 「Settings」→「Pages」で、Sourceを「Deploy from a branch」、ブランチを `main` / `(root)` にして保存。
3. 数分後に表示されるURLを開く。

## 3. 初回だけ
ログインすると「設定」が開くので、「初期データの取り込み」で、手元の `初期データ.json` を選ぶ。

## 使う人を追加・削除するとき
- 追加: Authenticationでユーザーを追加し、`allowed` にUIDを登録する。
- 削除: `allowed` のドキュメントを削除し、Authenticationのユーザーも削除する。

許可された人は、全員分の評価を閲覧・編集できます。
