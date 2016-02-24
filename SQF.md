
```
hint "Hello, world!";
```

### 基本構文

変数の宣言は以下のとおりである. この場合の`foo`は[識別子](https://community.bistudio.com/wiki/Identifier)である. 
識別子は英数字とアンダースコア(_)から構成され, 数字から始めることはできない.
また大文字・小文字は区別されない. 
文(Statement)の区切りを`;`で指定する.
```
foo = 0;
```

データ型は主に以下の3つである.

- 数字 (Number)
- 文字列 (String)
- 配列 (Array)

```
my_number = 100;
my_number = 3.1415;

my_string = "The pen is mightier than the sword";

my_array = [1, 2, 3];
my_array = ["one", "two", "three"];
my_nested_array = [[0, 0, 0], [1, 1, 1], [2, 2, 2]];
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



関数の宣言は以下のとおりである. `{`と`}`で囲まれた部分が処理内容である.
```
function = {
	
};

```

