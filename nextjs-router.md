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

# 採用基準

シンプルなプロジェクトならpageルーターの方がいい
直感的に使える

server componentを利用したいならapp router

今回ウェアラブルデバイスのデータを表示するので、
データ通信量が多いため、
server componetを採用したいため、
app routerを採用する