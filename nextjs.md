# Page Router

nextjsの従来のルーティングシステム

pagesディレクトリ内のフォイル構造がそのままURLパスになる

```
/pages
  ├── index.tsx        // ルートパス（/）
  ├── about.tsx        // /about
  ├── blog
  │   ├── index.tsx    // /blog
  │   └── [id].tsx     // /blog/:id
  └── api
      └── hello.ts     // /api/hello
```

# App Router

nextjs 13から導入された

appディレクトリを使用してルーティングする

```
/app
  ├── layout.tsx       // ルートレイアウト
  ├── page.tsx         // ルートパス（/）
  ├── about
  │   ├── layout.tsx   // /aboutのレイアウト
  │   └── page.tsx     // /about
  ├── blog
  │   ├── layout.tsx   // /blogのレイアウト
  │   ├── page.tsx     // /blog
  │   └── [id]
  │       └── page.tsx // /blog/:id
  └── api
      └── hello
          └── route.ts // /api/hello
```

# reactStrictMode

Reactの開発モードで使用される機能で、潜在的な問題を検出し、アプリケーションの品質を向上させるためのツール
意図しない副作用の検出、レガシーなライフサイクルメソッドの検出、
意図しない状態の変更の検出、重複キーの検出などができる。

このオプションは仕様で2回DOMをレンダリングするので、
どうしても2回サーバーに通信してしまう

あくまで開発時の検出ツールなので、
本番環境では無効化しておくこと

```
const nextConfig = {
    reactStrictMode: true,
};

export default nextConfig;
```

# 採用基準

シンプルなプロジェクトならpageルーターの方がいい
直感的に使える

server componentを利用したいならapp router

今回ウェアラブルデバイスのデータを表示するので、
データ通信量が多いため、
server componetを採用したいため、
app routerを採用する

# 認証


## セッション管理

認証情報のセッション管理にはCookieによる管理とデータベースで管理を行う方法がある。

### ステートレスセッション

1. セッションの署名に使用される秘密鍵を生成し、それを[環境変数](https://nextjs.org/docs/app/building-your-application/configuring/environment-variables)として保存します。 
1. セッション管理ライブラリを使用してセッション データを暗号化/復号化するロジックを記述します。
1. Next.js [cookies](https://nextjs.org/docs/app/api-reference/functions/cookies)API を使用して Cookie を管理します。

### データベースセッション

1. セッションとデータを保存するテーブルをデータベースに作成します (または、Auth ライブラリがこれを処理するかどうかを確認します)。
1. セッションの挿入、更新、削除機能を実装する
1. セッション ID をユーザーのブラウザに保存する前に暗号化し、データベースと Cookie が同期された状態を維持するようにします (これはオプションですが、[ミドルウェア](https://nextjs.org/docs/app/building-your-application/authentication#optimistic-checks-with-middleware-optional)での楽観的認証チェックには推奨されます)。

