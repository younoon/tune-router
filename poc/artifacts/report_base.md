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
| test | 0.241 | 0.160 | 455 / 1886 |

## Test Confusion Matrix

| actual \ predicted | Storage | Network | Coding | Security | Database | General |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Storage | 0 | 147 | 0 | 0 | 141 | 0 |
| Network | 0 | 223 | 0 | 0 | 34 | 0 |
| Coding | 5 | 89 | 0 | 16 | 119 | 25 |
| Security | 12 | 91 | 0 | 20 | 178 | 135 |
| Database | 0 | 115 | 0 | 2 | 181 | 11 |
| General | 0 | 58 | 0 | 65 | 188 | 31 |

## 誤分類例

- `Database` -> `Network` (0.804): MongoDBのレプリケーション遅延が大きいです。原因候補を整理してください。
- `Security` -> `Database` (0.629): Windows ServerのCVE-2024-3094について、影響範囲と一次対応を整理してください。
- `General` -> `Database` (0.989): 次の文章を短く要約してください。テーマは在庫管理です。
- `Storage` -> `Database` (0.860): ZFSのpool importが片系だけ失敗するです。確認すべきコマンドと順序を教えて。
- `Coding` -> `Database` (0.612): Playwrightで検索機能の単体テストを書く観点を整理してください。
- `Security` -> `Database` (0.948): GitLabのCVE-2021-44228について、影響範囲と一次対応を整理してください。
- `Database` -> `Network` (0.859): PostgreSQLのレプリケーション遅延が大きいです。原因候補を整理してください。
- `Coding` -> `Database` (0.914): Jestで非同期ジョブの単体テストを書く観点を整理してください。
- `Storage` -> `Network` (0.998): Cephのmdsが頻繁にtimeoutする原因を切り分けたい。
- `Security` -> `Network` (0.517): Active Directoryの認証ログから不審なログインを調査する観点を教えて。
- `Security` -> `Network` (0.520): TLS証明書更新後に一部端末だけ接続失敗が起きています。確認すべき点を教えて。
- `Database` -> `Network` (0.854): PostgreSQLのスロークエリを改善したいです。EXPLAINの見方と対処を教えて。
- `Database` -> `Network` (0.917): Redisのレイテンシ悪化が発生しています。メモリと永続化設定を確認したい。
- `General` -> `Database` (0.993): 次の文章を短く要約してください。テーマはプロジェクト管理です。
- `Coding` -> `Network` (0.556): Jestで検索機能の単体テストを書く観点を整理してください。
- `Coding` -> `Database` (0.801): このRustコードを保守しやすくリファクタリングする方針を提案してください。
- `Storage` -> `Database` (0.655): RAID構成でコントローラ交換が起きたときの復旧手順と避けるべき操作を教えて。
- `Coding` -> `Network` (0.891): RustでREST APIの認証を実装するサンプルを書いてください。
- `Security` -> `Network` (0.710): OpenSSLのCVE-2023-34362について、影響範囲と一次対応を整理してください。
- `General` -> `Database` (0.706): 次の文章を短く要約してください。テーマは生成AIです。

## 次の判断

- カテゴリ境界が下流アプリのRouter設定と一致しているか、実データで確認する
- 必要なら運用ログやレビュー済み質問を同じJSONスキーマに追加する
- Qwen2.5-0.5BのLoRA FT結果で誤分類例を見る
- 精度が不足する場合は、データ境界、学習率、epoch、LoRA rank、入力テンプレートを調整する
- 回答品質採点とOracleラベル生成は、複数モデル運用の価値が見えてから追加する
