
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
