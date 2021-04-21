axisraw axisName value

## パラメータ

|パラメーター|型|値|
|--|--|--|
|axisName|string|軸の名称|
|value|float|軸に設定する値(-1.0~1.0)

## 説明

アナログスティックの値を設定します。
軸の名称に関しては、InputManagerで設定されている内容を確認してください。

```
axisraw "Vertical" 0.5
wait "sec" 1.0
axisraw "Vertical" 0.0
wait "frame" 10
```
