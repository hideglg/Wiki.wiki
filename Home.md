[Markdown記法 チートシート](https://qiita.com/Qiita/items/c686397e4a0f4f11683d)

## html css
## python
### ccxt
* CCXT home (Github)

[https://github.com/ccxt/ccxt/tree/master/wiki](https://github.com/ccxt/ccxt/tree/master/wiki)
* CCXT document

[https://ccxt.readthedocs.io/en/latest/index.html](https://ccxt.readthedocs.io/en/latest/index.html)
* 取引所インスタンスの作成
```python
exchange = ccxt.binance()
```

* 板情報取得
```python
book = exchange.fetch_order_book('ETH/USDT')
```
* 各取引所の機能一覧を表示
```python
pprint(vars(exchange))
```
> ```python
> {'aiohttpProxy': None,
>  'aiohttpTrustEnv': False,
>  'api': {'dapiData': {'get': ['openInterestHist',
>                               'topLongShortAccountRatio',
>                               'topLongShortPositionRatio',
>                               'globalLongShortAccountRatio',
>                               'takerBuySellVol',
>                               'basis']},
>          'dapiPrivate': {'delete': ['order',
>                                     'allOpenOrders',
>                                     'batchOrders',
>                                     'listenKey'],
> ...
> ```
## wordpress

