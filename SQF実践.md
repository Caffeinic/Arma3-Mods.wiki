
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

## カメラ

以下のスクリプトを実行するとシネマモードに移行し
プレイヤを頭上からカメラが撮影する. 5秒経つと終了する.

```
0 spawn {
	_camera = "camera" camCreate [0,0,0];
	_camera cameraEffect ["internal", "back"];
	_camera camSetFOV 0.700;
	_camera camSetTarget player;
	_camera camSetRelPos [1, 1, 5];
	_camera camCommit 0;
	
	sleep 5;
	
	_camera cameraEffect ["terminate","back"];
	camDestroy _camera;
};
```

少し変更を加えるとカメラをスムーズに移動しながら撮影できる.
最初の`camCommit`コマンドでカメラの初期位置を設定する.
さらに`camSetRelPos`コマンドで目的座標を指定したあと, 
`camCommit`コマンドの引数にカメラの移動秒数を与え実行する.

```
0 spawn {
	_camera = "camera" camCreate [0,0,0];
	_camera cameraEffect ["internal", "back"];
	_camera camSetFOV 0.700;
	_camera camSetTarget player;
	_camera camSetRelPos [10, 10, 30];
	_camera camCommit 0;

	_camera camSetRelPos [1, 1, 5];
	_camera camCommit 5;
	sleep 5;
	
	_camera cameraEffect ["terminate","back"];
	camDestroy _camera;
};
```

## イベントハンドラ
何かかが起きたときにある処理を行いたいときがある. その場合[イベントハンドラ](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers)を用いる.

`対象 addEventHandler [種類, ブロック]`といった具合でイベント処理を登録する.

例えば以下のスクリプトはプレイヤが死んだときに`RIP!`と出力する.
```
player addEventHandler ["Killed", { hint "RIP!" }];
```

他の例として, インベントリを開いたときに `Open Sesame` と表示する.
```
player addEventHandler ["InventoryOpened", { hint "Open Sesame" }];
```

対象はプレイヤである必要はない. イベントの種類によって対象は異なる. 
`Killed`イベントは兵士や市民などの人間, さらに乗り物を対象にできる.
特にARMAでは人間や乗り物をユニット(Unit)と呼ぶ.

他にもリロードしたとき(Reload)やダメージを受けたとき(Hit)など[様々ある](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers).

