## プロキシ設定

### aptのプロキシ設定
`/etc/apt/apt.conf` に以下を記載する。

```
Acquire::http::Proxy "http://xx.xx.xx.xx:xxxx";
Acquire::https::Proxy "http://xx.xx.xx.xx:xxxx";
```

### システムのプロキシ設定
xxx

### dockerのプロキシ設定
xxx

## インストールするパッケージ
```
vim
openssh-server
sshpasss
make
gcc
gcc-g++
gdb
jq
git
curl
wget
net-tools
expect
```

## ~/.bashrc

history設定

## ~/.vimrc
