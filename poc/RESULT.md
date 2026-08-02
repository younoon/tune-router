# TuneRouter PoC Result

## Summary

`Qwen/Qwen2.5-0.5B` に6ラベル分類ヘッドを載せ、LoRA Fine-Tuningしたルータは、最終評価データで高い分類精度を確認できた。

| condition | accuracy | macro_f1 | correct / total |
| --- | ---: | ---: | ---: |
| LoRA Fine-Tuningあり | 0.994 | 0.994 | 1875 / 1886 |
| Fine-Tuningなし | 0.241 | 0.160 | 455 / 1886 |

FTありはFTなしに対して、accuracyで `+0.753`、macro_f1で `+0.834` 改善した。

## Dataset

最終データは下流Routerカテゴリに合わせた6ラベル構成。

| split | Storage | Network | Coding | Security | Database | General | total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| train | 1391 | 1387 | 1485 | 1886 | 1342 | 1294 | 8785 |
| dev | 319 | 351 | 273 | 456 | 347 | 361 | 2107 |
| test | 288 | 257 | 254 | 436 | 309 | 342 | 1886 |

## Fine-Tuned Result

LoRA FT後の評価結果。

| actual \ predicted | Storage | Network | Coding | Security | Database | General |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Storage | 287 | 0 | 1 | 0 | 0 | 0 |
| Network | 0 | 257 | 0 | 0 | 0 | 0 |
| Coding | 0 | 0 | 250 | 0 | 2 | 2 |
| Security | 0 | 0 | 0 | 435 | 0 | 1 |
| Database | 0 | 0 | 0 | 2 | 305 | 2 |
| General | 0 | 0 | 0 | 1 | 0 | 341 |

残りの誤分類は11件で、主に `Coding` / `Database` / `General` の境界が曖昧な短文や、SQL・API・暗号関連の混在文だった。

## No Fine-Tuning Baseline

LoRA adapterを使わず、ベースモデルに未学習の分類ヘッドを載せた状態で評価した結果。

| actual \ predicted | Storage | Network | Coding | Security | Database | General |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Storage | 0 | 147 | 0 | 0 | 141 | 0 |
| Network | 0 | 223 | 0 | 0 | 34 | 0 |
| Coding | 5 | 89 | 0 | 16 | 119 | 25 |
| Security | 12 | 91 | 0 | 20 | 178 | 135 |
| Database | 0 | 115 | 0 | 2 | 181 | 11 |
| General | 0 | 58 | 0 | 65 | 188 | 31 |

この比較は「FT済みadapter」と「未学習分類ヘッド」の比較であり、プロンプト分類によるゼロショットルーティングとの公平比較ではない。非FT方式と比較する場合は、ラベル候補をプロンプトで提示して生成結果を採点するゼロショット / few-shot 評価を別途行う必要がある。

## Interpretation

- LoRA FTにより、現行データセット上ではルータ分類が実用レベルまで改善した。
- `Storage` / `Network` / `Security` はほぼ安定している。
- 残る改善余地は、`Coding` と `Database` の境界、短い一般質問、SQLや暗号など複数カテゴリにまたがる質問の扱い。
- 実運用前には、運用ログやレビュー済み質問を追加し、同じJSONスキーマで継続評価する。

## Commands

Fine-Tuning:

```bash
uv run --project ./poc --system-certs python ./poc/src/cli.py train-qwen \
  --train ./poc/artifacts/train.json \
  --dev ./poc/artifacts/dev.json \
  --output ./poc/artifacts/qwen-router-lora
```

Evaluation:

```bash
uv run --project ./poc --system-certs python ./poc/src/cli.py evaluate-qwen \
  --adapter ./poc/artifacts/qwen-router-lora \
  --data ./poc/artifacts/test.json \
  --train ./poc/artifacts/train.json \
  --dev ./poc/artifacts/dev.json \
  --report ./poc/artifacts/report.md
```

No Fine-Tuning baseline:

```bash
uv run --project ./poc --system-certs python ./poc/src/cli.py evaluate-base-qwen \
  --data ./poc/artifacts/test.json \
  --train ./poc/artifacts/train.json \
  --dev ./poc/artifacts/dev.json \
  --report ./poc/artifacts/report_base.md
```
