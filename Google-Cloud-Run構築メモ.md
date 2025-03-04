# カスタムドメイン

Cloud Runでドメインマッピングの機能から設定することもできるが、
まだプレビュー版（5年以上前から）であることと、
レイテンシーが高くなる不具合が観測されている。

公式ではグローバル外部アプリケーションロードバランサを設定して、
カスタムドメインを入れることを推奨しているので、
頑張って設定する

## External Application Load Balancer (外部アプリケーションロードバランサ)

Google Cloud が提供する仮想的なロードバランサ

クライアントからのリクエストを受け、背後にある複数の Compute Engine VM や Cloud Storage バケット等にトラフィックを負荷分散 (ロードバランス) する

ロードバランサには9種類用意されている。

1. Global external Application Load Balancer
1. Global external Application Load Balancer (Classic)
1. Regional external Application Load Balancer
1. Regional internal Application Load Balancer
1. Global external proxy Network Load Balancer
1. Regional external proxy Network Load Balancer
1. Regional internal proxy Network Load Balancer
1. Regional external passthrough Network Load Balancer
1. Regional internal passthrough Network Load Balancer

Application Load Balancerはhttpを Network Load Balancerはtcp/udpを取り扱う

external ではパブリックIPアドレスが払い出される

# 認証について

Cloud Runを公開するとき、認証付きで公開することができる。
認証付きで公開した場合、そのままサービスURLから直接アクセスすることができなくなる。

アクセスする際はリクエストの認証ヘッダーにBearerトークンで認証する必要がある。

今回は利用しない

# トラフィック制御

cloud runが発行するデフォルトのurlは利用したくないが、
ロードバランサ経由カスタムドメインのみからアクセスして欲しい場合、
以下の設定から通信の制御を行うことが出来る

![image](https://github.com/user-attachments/assets/830dfc80-c85d-4f63-95eb-76ab83012122)

デフォルトのページはこんな感じでページが見えなくなる
ちなみに内部ネットワークからはデフォルトのURLは見えるので注意が必要
![image](https://github.com/user-attachments/assets/c42de810-cc48-4b79-a4aa-85b776af8740)








