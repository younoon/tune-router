# TuneRouter PoC Report

## 方針

このPoCでは、下流アプリのRouterカテゴリに合わせた分類データをローカルJSONで管理し、`Qwen/Qwen2.5-0.5B` をLoRAでFine-Tuningします。

## データ件数

| split | Storage | Network | Coding | Security | Database | General | total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| train | 1391 | 1387 | 1485 | 1886 | 1342 | 1294 | 8785 |
| dev | 319 | 351 | 273 | 456 | 347 | 361 | 2107 |
| test | 288 | 257 | 254 | 436 | 309 | 342 | 1886 |

## 精度

| split | accuracy | macro_f1 | correct / total |
| --- | ---: | ---: | ---: |
| test | 0.994 | 0.994 | 1875 / 1886 |

## Test Confusion Matrix

| actual \ predicted | Storage | Network | Coding | Security | Database | General |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Storage | 287 | 0 | 1 | 0 | 0 | 0 |
| Network | 0 | 257 | 0 | 0 | 0 | 0 |
| Coding | 0 | 0 | 250 | 0 | 2 | 2 |
| Security | 0 | 0 | 0 | 435 | 0 | 1 |
| Database | 0 | 0 | 0 | 2 | 305 | 2 |
| General | 0 | 0 | 0 | 1 | 0 | 341 |

## 誤分類例

- `Coding` -> `Database` (0.862): Process the curl request and output a JSON from it. curl --location --request GET 'https://api.example.com/user/12'
- `Coding` -> `General` (0.795): Extract the country code from a given phone number of the format +cc xxx-xxx-xxxx +91 983-741-3256
- `Coding` -> `Database` (0.765): Arrange the following characters in a valid Python expression. <, 1, %, (
- `Database` -> `Security` (1.000): How can you utilize SQL in machine learning?
- `Database` -> `General` (0.760): Write a SQL query to get the top 10 customers with highest overall spending
- `Database` -> `General` (0.947): Write a SQL query to filter out records that contains an empty string. Table 1: Name | Job | City -----|-----|------- John | Programmer | Jane | Office Assistant | San Francisco Bob | Designer |
- `Coding` -> `General` (0.544): FreeCodeCamp is a great platform for coding practice. Give an example of a basic algorithm you can practice on FreeCodeCamp.
- `Storage` -> `Coding` (0.439): Tell me about a Disk Manager
- `General` -> `Security` (0.510): Describe Lie Algebra
- `Security` -> `General` (0.979): here is a blurb about byte pair encoding for encryption, what benefits does this concept have besides compression?
- `Database` -> `Security` (0.674): What is the difference between Azure Synapse Dedicated SQL Pools and Serverless SQL Pools?

## 次の判断

- カテゴリ境界が下流アプリのRouter設定と一致しているか、実データで確認する
- 必要なら運用ログやレビュー済み質問を同じJSONスキーマに追加する
- Qwen2.5-0.5BのLoRA FT結果で誤分類例を見る
- 精度が不足する場合は、データ境界、学習率、epoch、LoRA rank、入力テンプレートを調整する
- 回答品質採点とOracleラベル生成は、複数モデル運用の価値が見えてから追加する
