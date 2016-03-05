
## 非同期処理

`spawn`コマンドを用いると非同期にブロックを実行できる. 
非同期ブロック内部では, `sleep`コマンドを実行できる. 
時間を開けて処理を行いたいときに`sleep`コマンドを使用する.
`argument`は任意の引数である.

```
argument spawn {
    // この部分が非同期
};
```

1秒の間隔でチャット欄に Eines, Twei, Dreiと表示する.
```
[] spawn {
    systemChat "Eines";
    sleep 1;
    systemChat "Twei";
    sleep 1;
    systemChat "Drei";
};
```

## プレイヤの取得
`player`コマンドを用いると, オブジェクト(Object)という特別な型の値としてプレイヤを取得できる. 

例えばプレイヤを頭上300mに移動してみる.

`modelToWorld`コマンドで相対位置を取得し, `setPos`コマンドで指定の位置に移動させる.
以下がそのスクリプトである. 

```
_p = player; //プレイヤを変数に割り当てる
_relativePos = [0, 0, 300]; // [X, Y, Z]の形式で相対座標を指定する. Zは垂直軸である
_targetPos = _p modelToWorld _relativePos; // プレイヤの位置を取得する
_p setPos _targetPos; // プレイヤを移動させる
```

省略してこのように書ける. Debug Consoleに貼り付けて実行させると良い.
```
player  setPos (player modelToWorld [0, 0, 300]);
```

## フェードイン・アウト
画面を黒に3秒かけてフェードアウトする.
```
cutText ["", "BLACK OUT", 3];
```

3秒かけてフェードインする. 元の画面に戻る.
```
cutText ["", "BLACK IN", 3];
```

文字も表示可能. 詳しい仕様は[本家](https://community.bistudio.com/wiki/cutText)を参照.
```
cutText ["whats up", "BLACK OUT", 3];
```
