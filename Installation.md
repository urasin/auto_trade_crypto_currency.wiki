## Installation

### Requirements
  - Ubunt16.04
  - python 3.6 more
  - influxdb

### Run
- influxdbを起動します。
- influxdbのユーザーを作成します。
- 環境変数を設定します。
  - [settings](https://github.com/urasin/auto_trade_crypto_currency/blob/master/settings/__init__.py)
  - [bitflyer_api_key](https://github.com/urasin/auto_trade_crypto_currency/blob/master/lib/bitflyer_order.py#L9)

```
pip install -r requirements.txt
./restart.sh # リスタートですが起動します。
```

### Scripts
- ./save_trade_data.sh  => bitflyerのデータをinfluxdbにためる部分
- ./execute_order.sh => 自動取り引きを実行する部分
- ./restart.sh => save_trade_data.shとexecute_order.shが同時に動きます。
