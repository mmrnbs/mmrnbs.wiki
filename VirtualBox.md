## ディスク容量を削減する

1. ゲストOS(Linux)上で下記コマンドを実行する。

    sudo dd if=/dev/zero of=zero bs=4k \rm zero

1. Windowsのコマンドプロンプトで下記コマンドを実行する
    1. 対象ディスクのUUIDを調べる
        ```
        VBoxManage.exe list hdds
        ```
    1. ディスクを圧縮する
        ```
        VBoxManage.exe modifyhd [UUID] --compact
        ```