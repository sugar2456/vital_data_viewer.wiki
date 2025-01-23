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