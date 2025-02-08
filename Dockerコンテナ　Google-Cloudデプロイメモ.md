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
# GCR に認証
gcloud auth configure-docker

# フロントエンドの Docker イメージをビルド
docker build -t gcr.io/[PROJECT_ID]/frontend:latest -f docker/frontend/Dockerfile .

# フロントエンドの Docker イメージを GCR にプッシュ
docker push gcr.io/[PROJECT_ID]/frontend:latest

# バックエンドの Docker イメージをビルド
docker build -t gcr.io/[PROJECT_ID]/backend:latest -f docker/backend/Dockerfile .

# バックエンドの Docker イメージを GCR にプッシュ
docker push gcr.io/[PROJECT_ID]/backend:latest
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
  --set-env-vars DATABASE_URL=""
```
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

 