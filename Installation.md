## Installation

### Requirements
  - Ubunt16.04
  - python 3.6 more
  - influxdb

### Run
- influxdbを起動します
- 環境変数を設定します。

```
pip install -f requirements.txt
./restart.sh # リスタートですが起動します。
```

- ./save_trade_data.sh  => bitflyerのデータをinfluxdbにためる部分
- ./execute_order.sh => 自動取り引きを実行する部分
- ./restart.sh => save_trade_data.shとexecute_order.shが同時に動きます。
