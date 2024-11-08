- `ps aux | grep xxxx` の結果から grep 自身のプロセスを除外する

      ps aux | grep [x]xxx

- psコマンドの結果から特定のフィールドを取得

      ps aux | grep XXXX | cut -d"," -f 3

- ldd

- man 3

- コマンドでcrontabにエントリを追加

      (crontab -l; echo "*/5 * * * * /path/to/script") | crontab -