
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

主な[データ型](https://community.bistudio.com/wiki/Data_Types)は以下の4つである. 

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

以下の単項演算子も同様である. 

| 単項演算子   | 意味           | 例  |
|:-------------:|:-------------:|:-----:|
|  +  | 符号保持    | +a |
|  -  | 符号反転   | -a |

`( )`を使って優先順位を明示する. 式の評価において`* / %`は 二項演算子`+ -`より優先順位が高い.
```
num = 5 * 0 + 1; // 1
num = 5 * (0 + 1); // 5
```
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

[繰り返し](https://community.bistudio.com/wiki/Control_Structures)を実現するには `while` `do` を用いる. `CONDITION`には条件式が入る.
```
while {CONDITION} do {
    
};

```

`for` `do`による繰り返しも存在する.
```
// for [BEGIN, CONDITION, STEP] do { };
for [{i = 0}, {i < 10}, {i = i + 1}] do {
    
};

for "i" from 0 to 9 do {

};
```

## コマンド

コマンドとは定義済みの処理のまとまりである. 関数に似ているが, SQF文法上区別される. 以下のように呼び出して使用する. 
ここでの`command`はコマンドの識別子であり, `parameter`は引数を示す. 
```
command parameter; // 1つの引数に対応したコマンドの呼び出し
parameter1 command parameter2; // 2つの引数に対応したコマンドの呼び出し
```

はじめのHello, worldで使用した`hint`は実はコマンドであり, 文字列を画面に[出力](https://community.bistudio.com/wiki/hint)する.
この他にも`systemChat`などの出力コマンドが存在する.

```
message = "Howdy";
hint message; // Howdy と出力する
// 数値など文字列以外を出力する場合, strコマンドを用いて文字列に変換する必要がある
hint (str 100); 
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

引数を伴って呼び出すには以下のようにする. `argument`は引数とする変数の識別子である.
```
argument call function;
```

渡された引数は以下のように受け取る. `_this`とは[魔法変数](https://community.bistudio.com/wiki/Magic_Variables)の1つで, 暗黙のうちに宣言される変数である.
```
function = {
    argument = _this;
};
```

複数の引数を渡すときは配列を使う. 
```
[argA, argB, argC] call function;
```

`select`コマンドを用いて配列の要素を取り出し, 複数の引数を受け取る.
```
function = {
    argA = _this select 0;
    argB = _this select 1;
    argC = _this select 2;
};
```

関数の戻り値は最後に評価された式で決まる. 例えばこの`double`関数は, 引数を倍した値を返す.
```
double = {
    _this * 2;
};

result = 100 call double; // 200
```

このような記述でも同様である.
```
double = {
    result = _this * 2;
    result;
};
```

## ローカル変数

ここまで簡単な説明のためにローカル変数を無視してきたが, 名前空間を汚染するため, これは本来よろしくない. 

[ローカル変数](https://community.bistudio.com/wiki/Variables)は `_` (アンダースコア)　を識別子のはじめにつけて宣言する. ローカル変数はそのスクリプトファイル内部のみでアクセスできる.
```
_localVariable = 0;
```

しかし, SQFの~~謎~~仕様により, これだけでは不十分であり, さらに `private` コマンドを使って明示してやる必要がある. 
仮に`private`がなければ, そのスコープ内で呼んだ関数の内部の変数と衝突する可能性がある.

```
function = {
    private ["_localVariable"];
    _localVariable = 0;
};
```

## 文字列操作

文字列を連結するとき 2項演算子 `+`が使える.
```
"hello" + "World" // helloWorld
```

配列の要素から連結文字列を構成するときは `joinString`[コマンド](https://community.bistudio.com/wiki/joinString)が適している.
```
["i", "can", "has", "cheezburger"] joinString " "; // i can has cheezburger
["i", "can", "has", "cheezburger"] joinString "-"; // i-can-has-cheezburger
```

文字列をフォーマットするには, `format`[コマンド](https://community.bistudio.com/wiki/format)を使う.
```
format ["welcome to %1, %2!", "my server", "john"]; // welcome to my server, john!
```

## 配列操作

要素を数え上げる・列挙するには `forEach`が適している. `_x`は[魔法変数](https://community.bistudio.com/wiki/Magic_Variables)であり, 各要素を表す.
```
// eins
// zwei
// drei
{ systemChat _x; } forEach ["eins", "zwei", "drei"];
```

配列の要素を取得するには `select`コマンドを用いる. 添字は 0 から始まる.
```
_array = [10, 20, 30, 40];
_array select 0; // 10
_array select 1; // 20
_array select 2; // 30
_array select 3; // 40
```

配列の要素を書き換えるには `set`(コマンド)[https://community.bistudio.com/wiki/set]を用いる.
```
_array = [10, 20, 30, 40];
_array set [0, 100];
_array; // [100, 20, 30, 40]
```

単なる変数のコピーでは配列をコピーすることはできない. 配列は常に参照渡しである. 配列をコピーするには 単項演算子`+`を用いる. 
```
_array = [0, 1, 2];

// 配列のコピー
_copy = +_array;
_copy deleteAt 0;
_copy; // [1, 2]
_array; // [0, 1, 2]

// 変数のコピー (参照渡し)
_ref = _array;
_ref deleteAt 0; // _refは_arrayを参照する
_array; // [1, 2]
```
配列の和集合(Union)には 2項演算子 `+` を用いる.
```
[0, 2, 4] + [1, 3, 5]; // [0, 1, 2, 3, 4, 5];
```

配列の差集合(Subtract)には 2項演算子 `-` を用いる.
```
[0, 1, 2, 3] - [2, 3, 4]; // [0, 1]
```

配列の積集合(Intersect)には `arrayIntersect` [コマンド](https://community.bistudio.com/wiki/arrayIntersect)を用いる.

```
[0, 1, 2, 3] arrayIntersect [2, 3, 4]; // [2, 3]
```

配列の後ろに要素を追加するには `pushBack` [コマンド](https://community.bistudio.com/wiki/pushBack) を用いる.

```
_array = [10, 20];
_array pushBack 30;
_array; // [10, 20, 30];
```

ある要素を削除するには `find` [コマンド](https://community.bistudio.com/wiki/find), `deleteAt` [コマンド](https://community.bistudio.com/wiki/deleteAt)を用いる. 

```
_array = [10, 20, 30, 40];
_removal = 30; // 削除する値
_index = _array find _removal;
if (_index != -1) then {
    _array deleteAt _index;
    _array; // [10, 20, 40]
}
else {
    // 削除する値が見つからない
};
```

要素を逆順にするには `reverse` [コマンド](https://community.bistudio.com/wiki/reverse)を用いる.
```
_array = [10, 20, 30, 40];
reverse _array;
_array; // [40, 30, 20, 10];
```

## クロージャ
SQFはローカル変数のキャプチャ機能を持たないので, クロージャの実現が難しい.
無理やり実現するなら以下のようになる. 配列の参照渡しを利用して変数を保持している.
```
// クロージャを作成する関数
make = {
    [[0], {
        private "_v";
        _v = (_this select 0) + 1;
        _this set [0, _v];
        _v;
    }];
};

// クロージャを呼び出す関数
delegate = {
    (_this select 0) call (_this select 1);
};

_closure = call make; // クロージャを作成
_closure call delegate; // 1
_closure call delegate; // 2
_closure call delegate; // 3

```

より汎用性を持たせるなら
```
make = {
    [[0], {
        private ["_env", "_arg", "_v"];
        _env = _this select 0;
        _arg = _this select 1;
        _v = (_env select 0) + 1 + _arg;
        _env set [0, _v];
        _v;
    }];
};

delegate = {
	private ["_closure", "_argument"];
	_closure = _this select 0;
	_argument = _this select 1;
	[_closure select 0, _argument] call (_closure select 1);
};

_closure = call make;
[_closure, 0] call delegate; // 1
[_closure, 0] call delegate; // 2
[_closure, 1] call delegate; // 4
[_closure, -1] call delegate; // 4

```

------
~~筆者が力尽きました.~~

より詳しい仕様は[本家](https://community.bistudio.com/wiki/Scripting_Commands_by_Functionality)を参照されたい.

> TODO (2016 02 24)
> Event Handlers
> Multiplayer Entity Locality