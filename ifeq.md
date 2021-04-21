ifeq Variable Variable ...

ifeq Variable Value ...

## パラメータ

|パラメータ|型|説明|
|--|--|--|
|VariableName|Variable|変数名|
|Value|int,float,string|値|

## 説明

条件式の右辺と左辺が等しい場合、次に続くコマンドを実行します。

```
int a 0
# LOOP

:::何か処理:::

ifeq a 100 goto BREAK
add a 1
goto LOOP

# BREAK
:::何か処理:::

```



```