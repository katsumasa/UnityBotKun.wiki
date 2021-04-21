mousebutton buttonNo type

## パラメータ

|パラメーター|型|内容|
|--|--|--|
|buttonNo|int|ボタンの番号|
|type|string|操作タイプ|

### 操作タイプ

|操作タイプ|内容|
|--|--|
|down|ボタンを押す|
|up|ボタンを放す|

## 説明

マウスのボタンに関するイベントを発生させます。
downを実行した場合、upが実行される迄downの状態を維持します。

```python
mousebutton 0 down
wait sec 0.5
mousebutton 0 up
```