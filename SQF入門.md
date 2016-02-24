
こんにちは.
```
hint "Hello, world!";
```

## 基本構文

[変数](https://community.bistudio.com/wiki/Variables)の宣言は以下のとおりである. この場合の`foo`は[識別子](https://community.bistudio.com/wiki/Identifier)である. 
識別子は英数字とアンダースコア(_)から構成され, 数字から始めることはできない.
また大文字・小文字は区別されない. 
文(Statement)の区切りを`;`で指定する.
```
foo = 0;
```

データ型は主に以下の4つである.

- 数字 (Number)
- 文字列 (String)
- 配列 (Array)
- ブーリアン型 (Boolean)

```
my_number = 100;
my_number = 3.1415;

my_string = "The pen is mightier than the sword";

my_array = [1, 2, 3];
my_array = ["one", "two", "three"];
my_nested_array = [[0, 0, 0], [1, 1, 1], [2, 2, 2]];

my_bool = true;
my_bool = false;
```

コメント行は`//`で始まる. `/*`と`*/`を用いて複数行をコメント指定できる. 
```
// this is a line comment

/*
This is
a very long
comment
*/
```

[算術演算子](https://community.bistudio.com/wiki/Operators)は以下のものが使える.

| 算術演算子       | 意味           | 例  |
|:-------------:|:-------------:|:-----:|
|  +  | 加算       | a + b |
|  -  | 減算   | a - b |
|  * | 乗算     |  a * b |
|  / | 除算     |  a / b |
|  % | 剰余   |  a % b |
|  ^ | 累乗     | a ^ b |

以下の単項演算子も同様に使用可能である. 

| 単項演算子   | 意味           | 例  |
|:-------------:|:-------------:|:-----:|
|  +  | 符号保持    | +a |
|  -  | 符号反転   | -a |

## 制御構文

[条件分岐](https://community.bistudio.com/wiki/Control_Structures)は以下のとおりである. `{`と`}`で囲まれた部分(ブロック)に処理内容を記述する. 
この場合, 変数`condition`が`1`ならば, then ブロックを実行する. `==`は等価を表す比較演算子である. 
```
if (condition == 1) then {

};
```

`else`を必要とするときはこのように続けて書く. 
```
if (condition == 1) then {
    // 条件が真のとき
}
else {
    // 条件が偽のとき
};
```

比較演算子はこれらがある.

| 比較演算子       | 意味           | 例  |
|:-------------:|:-------------:|:-----:|
|  ==  | 等しい       | a == b |
|  !=  | 等しくない   | a != b |
|  < | より少ない     |  a < b |
|  > | より多い     |  a > b |
|  <= | より少ないか等しい   |  a <= b |
|  >= | より多いか等しい     |  a >= b |

より複雑な条件式をつくるには, 論理演算子を用いる.

| 論理演算子        | 意味           | 例  |
|:-------------:|:-------------:|:-----:|
|  &&  | かつ       | a == b && a == c |
|  \|\|  | または   | a == b \|\| a == c |
|  !   | 否定 | !(a == b) |

## コマンド

コマンドとは定義済みの処理のまとまりである. 関数に似ているが, SQF文法上区別される. 以下のように呼び出して使用する. 
ここでの`command`はコマンドの識別子であり, `parameter`は引数を示す. 
```
command parameter; // 1つの引数に対応したコマンドの呼び出し
parameter1 command parameter2; // 2つの引数に対応したコマンドの呼び出し
```

## 関数

関数の宣言は以下のとおりである. `{`と`}`で囲まれた部分(ブロック)に処理内容を記述する. コマンドとは区別する. 
```
function = {
	
};
```

関数の呼び出しは以下のようにする. `call`はコマンドである. `function`は関数の識別子である.
``` 
call function;
```

引数を伴って呼び出すには以下のようにする. `argument`は引数であり, しばしば配列で複数の値を渡す.
```
argument call function;
```
