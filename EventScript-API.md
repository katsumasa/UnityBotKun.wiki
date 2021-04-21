# Event Scriptで使用出来るAPI

EventScript内では幾つかの命令が使用出来ます。

## Input命令セット

|コマンド名|概要|
|--|--|
|[touch](https://github.com/katsumasa/UnityBotKun/wiki/touch)|Touchイベントを発生させる|
|[button](https://github.com/katsumasa/UnityBotKun/wiki/button)|Buttonイベントを発生させる|
|[axisraw](https://github.com/katsumasa/UnityBotKun/wiki/axisraw)|AxisRawイベントを発生させる|
|[mousebutton](https://github.com/katsumasa/UnityBotKun/wiki/mousebutton)|Mouseボタン入力イベントを発生させる|
|[mousepos](https://github.com/katsumasa/UnityBotKun/wiki/mousepos)|Mouseの座標移動イベントを発生させる  |

## 代入

|コマンド名|概要|
|--|--|
|[set](https://github.com/katsumasa/UnityBotKun/wiki/set)|左辺の変数に右辺の変数もしくは値をセットする|

## 四則演算

|コマンド名|概要|
|--|--|
|[add](https://github.com/katsumasa/UnityBotKun/wiki/add)|加算処理を行う|
|[sub](https://github.com/katsumasa/UnityBotKun/wiki/sub)|減算処理を行う|
|[mul](https://github.com/katsumasa/UnityBotKun/wiki/mul)|乗算を処理行う|
|[div](https://github.com/katsumasa/UnityBotKun/wiki/div)|除算処理を行う|

## 条件分岐

|コマンド名|概要|
|--|--|
|[ifeq](https://github.com/katsumasa/UnityBotKun/wiki/ifeq)|比較する項目が等しい場合、後に続くコマンドを実行する|
|[ifno](https://github.com/katsumasa/UnityBotKun/wiki/ifno)|比較する項目が等しくない場合、後に続くコマンドを実行する|
|[ifls](https://github.com/katsumasa/UnityBotKun/wiki/ifls)|比較する項目の左辺が右辺未満の場合、後に続くコマンドを実行する|
|[ifle](https://github.com/katsumasa/UnityBotKun/wiki/ifle)|比較する項目の左辺が右辺以下の場合、後に続くコマンドを実行する|
|[ifgr](https://github.com/katsumasa/UnityBotKun/wiki/ifgr)|比較する項目の左辺が右辺より大きい場合、後に続くコマンドを実行する|
|[ifge](https://github.com/katsumasa/UnityBotKun/wiki/ifge)|比較する項目の左辺が右辺以上の場合、後に続くコマンドを実行する|


## イベントスクリプト制御系

|コマンド名|概要|
|--|--|
|[goto](https://github.com/katsumasa/UnityBotKun/wiki/goto)|指定されたラベルの行へジャンプします|
|[wait](https://github.com/katsumasa/UnityBotKun/wiki/wait)|指定された条件を満たす迄、イベントスクリプトの実行を停止します。|

## その他

|コマンド名|概要|
|--|--|
|[#](https://github.com/katsumasa/UnityBotKun/wiki/label)|ラベル|
|[:](https://github.com/katsumasa/UnityBotKun/wiki/comment)|コメント行|
|[print](https://github.com/katsumasa/UnityBotKun/wiki/print)|コンソールに文字列を出力します|

