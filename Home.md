## html css
## python
### ccxt
* CCXT home (Github)
`https://github.com/ccxt/ccxt/tree/master/wiki`
* CCXT document
`https://ccxt.readthedocs.io/en/latest/index.html`
* 板情報取得
```python
book = exchange.fetch_order_book('ETH/USDT')
```
* 各取引所の機能一覧を表示
```python
exchange = ccxt.binance()
pprint(vars(exchange))
```
```python
{'aiohttpProxy': None,
 'aiohttpTrustEnv': False,
 'api': {'dapiData': {'get': ['openInterestHist',
                              'topLongShortAccountRatio',
                              'topLongShortPositionRatio',
                              'globalLongShortAccountRatio',
                              'takerBuySellVol',
                              'basis']},
         'dapiPrivate': {'delete': ['order',
                                    'allOpenOrders',
                                    'batchOrders',
                                    'listenKey'],
...

```
## wordpress

