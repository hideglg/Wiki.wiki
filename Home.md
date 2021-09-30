[Markdown記法 チートシート](https://qiita.com/Qiita/items/c686397e4a0f4f11683d)

## html css
## python
### <br>python本体
* 辞書からキーだけを取り出す

[https://www.javadrive.jp/python/dictionary/index8.html](https://www.javadrive.jp/python/dictionary/index8.html)

リストではなく、dict_keys 型の値として取得される。
コンストラクタの引数とすることでリストとして取り出せる。

```python
mylist = list(mydict.keys())
```
<br>

* continueとbreakとpassの違い

continue：1回スキップ　break：ループから抜ける　pass：何もしない<br>
<br>

* listの並び替え<br>

sort():メソッド。元のリストを変更する。
```python
org_list.sort()
```
sorted()：関数。ソート後のリストを返す。
```python
sorted_list = sorted(org_list)
```
<br>

* 辞書のvalueにオブジェクトも指定できる。

```python
exchange_name_and_inst_dict = {"binance":ccxt.binance(),"bybit":ccxt.bybit(),"zaif":ccxt.zaif()}
```
<br>

### <br>ccxt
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

