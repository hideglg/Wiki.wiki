[Markdown記法 チートシート](https://qiita.com/Qiita/items/c686397e4a0f4f11683d)

## <br>python本体

* クラス

参考：https://qiita.com/motoki1990/items/376fc1d1f3d59c960f5c

* クラス変数とインスタンス変数の違い

参考：https://uxmilk.jp/41600

* 辞書からキーだけを取り出す

参考：https://www.javadrive.jp/python/dictionary/index8.html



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

* range()で、連番のリスト作成。zipで連番のリストと元のリストを合わせて、dictで辞書化。
> ```python
> ['BTC/USDT', 'ETH/USDT', 'ETH/BTC']
> ```

```python
Master_dict_coin_symbol_keys = dict(zip(range(len(Master_dict_coin_symbol_keys)),Master_dict_coin_symbol_keys))
```

> ```python
> {0: 'BTC/USDT', 1: 'ETH/USDT', 2: 'ETH/BTC'}
> ```

* エラー処理

sys.exc_info()でも出せるが、基本的にはtry～except節で、

```python
try:
　　#何らかの処理
except NameError as e:
    print('Name not defined!')
    print(type(e)) # <class 'NameError'>
    print(e) # name 'foo' is not defined
```

などとするべき

* 文字列フォーマット

Python3.6からf文字列（f-strings、フォーマット文字列、フォーマット済み文字列リテラル）という仕組みが導入され、冗長だった文字列メソッドformat()をより簡単に書けるようになった。

参考：https://note.nkmk.me/python-f-strings/

```python
print('{} and {}'.format(a, b))

print(f'{a} and {b}')
```

書式は：の後に指定する。

```python
# datatimeオブジェクトを、時間：分で表示
print(f"{now:%H:%M}")

# 小数点２桁まで表示
print(f"{average_price:.2f})
```






## <br>pandas
* マルチインデックスの要素抽出

参考：https://own-search-and-study.xyz/2020/03/08/pandas-multiindex-master/#i-5

* matplotlibのちょうどいいフォーマット

参考：https://messefor.hatenablog.com/entry/2017/02/11/191426

※ここで変数を確認すること。

参考：https://own-search-and-study.xyz/2016/08/03/pandas%E3%81%AEplot%E3%81%AE%E5%85%A8%E5%BC%95%E6%95%B0%E3%82%92%E4%BD%BF%E3%81%84%E3%81%93%E3%81%AA%E3%81%99/



## <br>ccxt
* CCXT home (Github)

参考：https://github.com/ccxt/ccxt/tree/master/wiki
* CCXT document

参考：https://ccxt.readthedocs.io/en/latest/index.html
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

* 取引所ごとに必要な引数を表示。

```python
print(exchange.requiredCredentials)
```

> ```python
> {'apiKey': True, 'secret': True, 'uid': False, 'login': False, 'password': False, 'twofa': False, 'privateKey': False, 'walletAddress': False, 'token': False}
> ```


