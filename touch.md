touch type fingerId ObjectName

touch type fingerId x y

## パラメータ

|パラメータ名|型|概要|
|--|--|--|
|type|string|touchの種別|
|fingerId|int|タッチした指の識別子|
|ObjectName|string|タッチするオブジェクト名|
|x,y|float|タッチする座標|

### touchの種別

|touchの種別|概要|
|--|--|
|begin|タッチを開始する|
|move|移動する|
|ended|指を話す|

## 説明

タッチイベントを発生させます。
タッチbegin,moveを行った場合、次のフレームから押された状態をキープします。
touchを終了させる場合、明示的にendedを実行してください。


```
touch begin 0 "BOX"
wait frame 1
touch ended 0
```