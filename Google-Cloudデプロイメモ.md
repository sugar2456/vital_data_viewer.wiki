1. Google Cloud SDKをインストール
```
gcloud --version
```
2. プロジェクトの設定
```
gcloud config set project [PROJECT_ID]
```
3. Docker イメージのビルドとプッシュ
```
# google artifactr registry に認証
gcloud auth configure-docker

# フロントエンドの Docker イメージをビルド
docker build -f docker/frontend/Dockerfile -t [image-name:tagx] .

# フロントエンドの Docker イメージを GCR にプッシュ
docker push [image-name:tagx]

# バックエンドの Docker イメージをビルド
docker build -f docker/backend/Dockerfile -t [image-name:tagx] .

# バックエンドの Docker イメージを GCR にプッシュ
docker push [image-name:tagx]
```

4. Cloud SQL インスタンスの作成
```
gcloud sql instances create my-sql-instance --region=us-central1
gcloud sql databases create demo --instance=my-sql-instance
gcloud sql users set-password root --host=% --instance=my-sql-instance --password=[PASSWORD]
```

5. Cloud Runにデプロイ
```
# フロントエンドのデプロイ
gcloud run deploy frontend-service \
  --image gcr.io/[PROJECT_ID]/frontend:latest \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated

# バックエンドのデプロイ
gcloud run deploy backend-service \
  --image gcr.io/[PROJECT_ID]/backend:latest \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars DATABASE_URL=database_url,FITBIT_CLIENT_ID=your_cloud_client_id,FITBIT_CLIENT_SECRET=your_cloud_client_secret,...
```

以下のシークレット情報はコマンドで設定する。

* FITBIT_CLIENT_ID
* FITBIT_CLIENT_SECRET
* DB_USERNAME
* DB_PASSWORD
* MAIL_USERNAME
* MAIL_PASSWORD
* SECRET_KEY


6. Nginx の設定
```
# Nginx の Docker イメージをビルド
docker build -t gcr.io/[PROJECT_ID]/nginx:latest -f docker/nginx/Dockerfile .

# Nginx の Docker イメージを GCR にプッシュ
docker push gcr.io/[PROJECT_ID]/nginx:latest

# Nginx のデプロイ
gcloud run deploy nginx-service \
  --image gcr.io/[PROJECT_ID]/nginx:latest \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

# デプロイしたコンテナの削除

```
gcloud run services delete [コンテナ名] --region [リージョン名]
```

 