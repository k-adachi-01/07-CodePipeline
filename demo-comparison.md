# 脆弱性スキャン - 成功・失敗パターン比較表

このドキュメントは、ECR脆弱性スキャンの2つのパターンを比較します。

## 📊 パターン比較表

| 項目 | ✅ 成功パターン | ❌ 失敗パターン |
|------|----------------|----------------|
| **使用ファイル** | `Dockerfile` | `Dockerfile.vulnerable` |
| **ベースイメージ** | `nginx:1.27-alpine` | `nginx:1.19-alpine` |
| **イメージの状態** | 最新・セキュアパッチ適用済み | 古いバージョン・既知の脆弱性あり |
| **タグ例** | `demo-app:safe` | `demo-app:vulnerable` |
| **スキャン結果** | CRITICAL: 0件<br>HIGH: 0件 | CRITICAL: 3件以上<br>HIGH: 10件以上 |
| **buildspec.ymlの判定** | ✅ 合格（exit 0） | ❌ 失敗（exit 1） |
| **パイプラインの挙動** | Build → Deploy実行 | Buildで停止、Deploy中止 |
| **用途** | 本番デプロイ | 学習・デモ用のみ |

## 🔍 詳細な違い

### ✅ 成功パターン（Dockerfile）

```dockerfile
FROM --platform=linux/amd64 nginx:1.27-alpine
```

**特徴：**
- 最新の安定版nginxを使用
- セキュリティパッチが最新
- Alpine Linuxベースで軽量
- 本番環境で使用可能

**期待されるスキャン結果：**
```json
{
    "MEDIUM": 0-3,
    "LOW": 0-5,
    "INFORMATIONAL": 0-2
}
```

### ❌ 失敗パターン（Dockerfile.vulnerable）

```dockerfile
FROM --platform=linux/amd64 nginx:1.19-alpine
```

**特徴：**
- 2020年リリースの古いバージョン
- 既知の脆弱性が未修正
- **学習・デモ目的でのみ使用**
- 本番環境では絶対に使用しない

**期待されるスキャン結果：**
```json
{
    "CRITICAL": 3-10,
    "HIGH": 10-20,
    "MEDIUM": 15-30,
    "LOW": 20-40
}
```

## 🧪 テスト手順

### 1. 両パターンのビルド

```bash
# 成功パターン
docker build --platform linux/amd64 -t demo-app:safe -f Dockerfile .

# 失敗パターン
docker build --platform linux/amd64 -t demo-app:vulnerable -f Dockerfile.vulnerable .
```

### 2. ECRへプッシュ

```bash
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# 成功パターン
docker tag demo-app:safe ${AWS_ACCOUNT_ID}.dkr.ecr.ap-northeast-1.amazonaws.com/test/demo-app:safe
docker push ${AWS_ACCOUNT_ID}.dkr.ecr.ap-northeast-1.amazonaws.com/test/demo-app:safe

# 失敗パターン
docker tag demo-app:vulnerable ${AWS_ACCOUNT_ID}.dkr.ecr.ap-northeast-1.amazonaws.com/test/demo-app:vulnerable
docker push ${AWS_ACCOUNT_ID}.dkr.ecr.ap-northeast-1.amazonaws.com/test/demo-app:vulnerable
```

### 3. スキャン結果の確認（Inspector API）

```bash
# スキャン完了まで5〜15分かかる場合があります

# 成功パターンの確認
aws inspector2 list-findings \
    --filter-criteria '{"ecrImageRepositoryName":[{"comparison":"EQUALS","value":"test/demo-app"}],"ecrImageTags":[{"comparison":"EQUALS","value":"safe"}]}' \
    --region ap-northeast-1 \
    --max-results 10

# 失敗パターンの確認
aws inspector2 list-findings \
    --filter-criteria '{"ecrImageRepositoryName":[{"comparison":"EQUALS","value":"test/demo-app"}],"ecrImageTags":[{"comparison":"EQUALS","value":"vulnerable"}]}' \
    --region ap-northeast-1 \
    --max-results 10
```

## 💡 学習のポイント

### 成功パターンから学べること
1. 最新のベースイメージを使用することの重要性
2. セキュリティパッチの適用が脆弱性を減らすこと
3. スキャンに合格するイメージの特徴

### 失敗パターンから学べること
1. 古いイメージのリスク
2. 脆弱性スキャンの実効性
3. CI/CDパイプラインでのセキュリティゲート機能
4. CRITICAL脆弱性がデプロイをブロックする仕組み

## ⚠️ 重要な注意事項

**Dockerfile.vulnerableについて：**
### 追加の注意（Enhanced Scanning 特有）
- `UNSUPPORTED_MEDIA_TYPE` が出る場合は、マルチアーキで `OCI index`/`manifest list` をプッシュしている可能性があります。単一プラットフォームで再ビルドしてください。
- 直近14日以内にプッシュされたタグのみが自動対象です。古いタグは再プッシュしてください。
- これは**教育・デモ目的専用**です
- 本番環境では絶対に使用しないでください
- 意図的に古いイメージを使用して脆弱性を含めています
- セキュリティリスクの理解と、スキャン機能の動作確認に使用してください

## 🔄 CodePipelineでの切り替え方法

buildspec.ymlの32行目を変更することで、パターンを切り替えられます：

**成功パターン（デフォルト）:**
```yaml
- docker build --platform linux/amd64 -t $IMAGE_REPO_NAME:$IMAGE_TAG .
```

**失敗パターン（デモ用）:**
```yaml
- docker build --platform linux/amd64 -t $IMAGE_REPO_NAME:$IMAGE_TAG -f Dockerfile.vulnerable .
```

## 📈 期待される動作フロー

### 成功パターンのフロー
```
コミット → Pipeline起動 → ソース取得 → ビルド → ECR Push
→ スキャン実行 → CRITICAL=0 → ✅ スキャン合格
→ buildspec.ymlチェック合格 → Deploy実行 → ✅ 完了
```

### 失敗パターンのフロー
```
コミット → Pipeline起動 → ソース取得 → ビルド → ECR Push
→ スキャン実行 → CRITICAL>0 → ❌ スキャン不合格
→ buildspec.ymlチェック失敗（exit 1） → ❌ Build失敗
→ Deploy中止
```

## 🎓 まとめ

この2つのパターンを比較することで、以下を実体験できます：

1. **脆弱性スキャンの重要性** - 古いイメージのリスクを可視化
2. **自動化されたセキュリティゲート** - CRITICALがあると自動でブロック
3. **安全なCI/CDの実装** - スキャン結果をパイプラインに組み込む方法
4. **ベストプラクティス** - 常に最新の安定版イメージを使用する

この知識を実際のプロジェクトに活かし、セキュアなコンテナデプロイメントを実現しましょう！

