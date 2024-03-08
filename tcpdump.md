インタフェースの一覧を表示する

    tcpdump -D

loはループバック

ファイル出力

    tcpdump -i enp0s3 -w result.pcap

フィルタリング例（送信元ホスト、宛先ポート範囲指定）

    tcpdump -i lo src host 192.168.0.123 tcp dst portrange 10000-10010 