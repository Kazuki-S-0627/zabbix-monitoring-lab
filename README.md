# Zabbix ログ監視ホームラボ

Docker上にZabbix監視基盤を構築し、ログ監視によるアラート検知〜復旧確認までの一連の流れを実際に手を動かして検証した記録。

## 目的

- データセンター/インフラ運用における「監視 → 異常検知 → アラート → エスカレーション」の仕組みを、実際に手を動かして体験する

## 環境構成

- **ホスト**: MacBook Air (M4) / Docker Desktop
- **構成**: docker-compose で以下4コンテナを起動
  - `mysql-server` (MySQL 8.0) — Zabbixのバックエンドデータベース
  - `zabbix-server` — 監視データの収集・トリガー評価を行う中核
  - `zabbix-web` — Web管理画面(nginx + PHP)
  - `zabbix-agent` — 監視対象ホスト側で動くエージェント

```yaml
# docker-compose.yml (抜粋)
services:
  mysql-server:
    image: mysql:8.0
    ...
  zabbix-server:
    image: zabbix/zabbix-server-mysql:latest
    ...
  zabbix-web:
    image: zabbix/zabbix-web-nginx-mysql:latest
    ports:
      - "8080:8080"
    ...
  zabbix-agent:
    image: zabbix/zabbix-agent:latest
    volumes:
      - ./sample-logs:/var/log/sample
    ...
```

起動: `docker compose up -d`
Web UI: `http://localhost:8080` (Admin / zabbix)

## つまずいたポイント

| 症状 | 原因 | 対処 |

| Host作成時 "IP address: Invalid IP address" | コンテナ名(`zabbix-agent`)をIP欄に入力していた | DNS name欄に入力し、Connect toを「DNS」に切り替え |

コンテナ間はDocker内部ネットワークでコンテナ名による名前解決ができるため、IPを固定する必要がない。

## ログ監視の設定

### Item(監視項目)

- **Type**: Zabbix agent (active)
- **Key**: `log[/var/log/sample/app.log]`
- **Type of information**: Log
- **Update interval**: 10s

### Trigger(アラート条件)

- **Expression**:
  ```
  find(/Local-Agent/log[/var/log/sample/app.log],,"like","ERROR")=1
  ```
- **Severity**: Average
- **OK event generation**: Expression(条件を満たさなくなれば自動復旧)

### 検証結果

1. ログに `ERROR` を含む行を追記 → 約10秒後にダッシュボードの Current problems に検知・表示された
2. その後、正常系(INFOなど)の行を追記 → Problem が自動的にクリアされ、OK状態に復旧した

```bash
# 異常を発生させる
echo "$(date '+%Y-%m-%d %H:%M:%S') ERROR Something went wrong" >> sample-logs/app.log

# 復旧させる
echo "$(date '+%Y-%m-%d %H:%M:%S') INFO Recovered" >> sample-logs/app.log
```

## 障害対応フローの整理(監視 → エスカレーションの型)


| フェーズ | 監視システムの動き | DC/ITインフラでの一般的な対応 |

| ① 検知 | Zabbix agentがログを常時監視、パターンマッチでトリガー発火 | 監視ツール(Zabbix）がアラートを自動発報 |
| ② 一次切り分け | Severity(重要度)で緊急度を判断 | Severity/優先度に応じて対応順序を決定 |
| ③ 原因調査 | ログの詳細内容・発生時刻・関連イベントを確認 | ログ・メトリクス・関連チケットの相関確認 |
| ④ エスカレーション | (本ラボ未実装)| オンコール担当・上位エンジニアへのエスカレーション |
| ⑤ 復旧確認 | OK event generationで自動的にProblem解消を検知 | 監視上の指標が正常値に戻ったことを確認しクローズ |
| ⑥ 記録・振り返り | (次のステップで実施予定) | 日報・引継ぎ書への記録、再発防止検討  ポストモーテム、runbookの更新 |


## 今後試したいこと

- [ ] Zabbix Actions機能でメール通知(検知→通知の自動化)
- [ ] Severity別に複数トリガーを設定(WARNING/ERROR/CRITICALの切り分け)
- [ ] SNMP監視でネットワーク機器監視も体験

## 振り返り
- 「監視ツールを個人で構築し、検知〜アラート〜復旧確認までの一連の流れを実際に動かして確認した」