# TuneRouter PoC Report

## 方針

このPoCでは、下流アプリのRouterカテゴリに合わせた分類データをローカルJSONで管理し、`Qwen/Qwen2.5-0.5B` をLoRAでFine-Tuningします。

## データ件数

| split | Storage | Network | Coding | Security | Database | General | total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| train | 695 | 694 | 1447 | 1886 | 825 | 1294 | 6841 |
| dev | 171 | 203 | 269 | 456 | 232 | 361 | 1692 |
| test | 139 | 109 | 250 | 435 | 189 | 345 | 1467 |

## 精度

| split | accuracy | macro_f1 | correct / total |
| --- | ---: | ---: | ---: |
| test | 0.993 | 0.992 | 1456 / 1467 |

## Test Confusion Matrix

| actual \ predicted | Storage | Network | Coding | Security | Database | General |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Storage | 138 | 0 | 1 | 0 | 0 | 0 |
| Network | 0 | 108 | 1 | 0 | 0 | 0 |
| Coding | 0 | 0 | 247 | 0 | 2 | 1 |
| Security | 0 | 0 | 0 | 435 | 0 | 0 |
| Database | 0 | 0 | 2 | 1 | 184 | 2 |
| General | 0 | 0 | 0 | 1 | 0 | 344 |

## 誤分類例

- `Coding` -> `Database` (0.806): Process the curl request and output a JSON from it. curl --location --request GET 'https://api.example.com/user/12'
- `Storage` -> `Coding` (0.997): Create a basic REST API for getting information about weather for specific cities. 3 cities with their respective latitude and longitude: - New York City (40.7128°N, 74.0060°W) - Los Angeles (34.0522°N, 118.2437°W) - San Francisco (37.7749°N, 122.4194°W)
- `Coding` -> `General` (0.961): Extract the country code from a given phone number of the format +cc xxx-xxx-xxxx +91 983-741-3256
- `Database` -> `Coding` (1.000): Write a code to search a list of integers and print the index of the first matched item. nums=[4, 7, 1, 2, 5], target=7
- `Coding` -> `Database` (0.673): Arrange the following characters in a valid Python expression. <, 1, %, (
- `Network` -> `Coding` (1.000): Design an algorithm to eliminate duplicate elements in a given array. Array: [1, 5, 1, -2, 5]
- `Database` -> `Security` (1.000): How can you utilize SQL in machine learning?
- `Database` -> `General` (0.687): Write a SQL query to get the top 10 customers with highest overall spending
- `Database` -> `Coding` (1.000): Given a string and an index, create a function to return the character at the given index in the string. string = "Hello" index = 3
- `Database` -> `General` (0.969): Write a SQL query to filter out records that contains an empty string. Table 1: Name | Job | City -----|-----|------- John | Programmer | Jane | Office Assistant | San Francisco Bob | Designer |
- `General` -> `Security` (0.863): What is the difference between Azure Synapse Dedicated SQL Pools and Serverless SQL Pools?

## 次の判断

- カテゴリ境界が下流アプリのRouter設定と一致しているか、実データで確認する
- 必要なら運用ログやレビュー済み質問を同じJSONスキーマに追加する
- Qwen2.5-0.5BのLoRA FT結果で誤分類例を見る
- 精度が不足する場合は、データ境界、学習率、epoch、LoRA rank、入力テンプレートを調整する
- 回答品質採点とOracleラベル生成は、複数モデル運用の価値が見えてから追加する
