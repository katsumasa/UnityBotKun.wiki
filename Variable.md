# 変数

イベントスクリプト内では変数を利用することが出来ます。

## 使用出来る変数の型の一覧

|型|概要|
|--|--|
|int|整数型|
|float|実数型|
|string|文字列型|

## 宣言方法

```
int a
float b
string c
```

## リテラル

宣言時に値を代入する場合、変数名の後にスペースを入れて値を記述します。

```
int a 100
float b 12.34
string c "Hello"
```

## 代入方法

イベントスクリプト中に、変数には値もしくは値を代入することが出来ます。
文字列はダブルクォーテーションで括り付けて使用してください。

```
set a 1234
set b 5.678
set c "World"

int d 5678
float e 9.0
string f "Boo"

set a d
set b d
set c f
```

