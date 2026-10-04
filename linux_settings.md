# 初期設定
## historyの設定
セットアップをどのように行ったか、などの記録を残しておくため、まず最初にヒストリの設定を行う。

    vi ~/.bashrc

で、以下を記載する。

    # historyサイズ
    HISTSIZE=10000
    HISTFILESIZE=20000

    # 重複・先頭スペース付きコマンドを保存しない
    HISTCONTROL=ignoreboth:erasedups

    # タイムスタンプを表示
    HISTTIMEFORMAT='%F %T '

    # history追記モード
    shopt -s histappend

    # 各コマンド実行ごとにhistory保存
    PROMPT_COMMAND='history -a'

## パッケージのインストール(Ubuntuを想定)
    sudo apt update
    sudo apt upgrade
    sudo apt install \
      build-essential \
      git \
      curl \
      wget \
      vim \
      htop \
      tree \
      zip \
      unzip \
      net-tools \
      bzip2 \
      jq \
      openssh-server \
      nkf \
      iconv \
      gcc \
      make \
      ufw \
      nmap \
      cifs-utils \
      python3 \
      gedit \
      gparted \
      ibus-mozc \
      tmux \
      ripgrep \
      smbclient \
      ncdu \
      iftop \
      iotop \
      apt-transport-https \
      expect \
      sshpass

## 日本入力語環境の有効化
    ibus restart

## vimの設定
    vi ~/.vimrc

で以下を記載する。

    " ==============================================================================
    "  Vim おすすめ基本設定 (.vimrc)
    " ==============================================================================

    " ------------------------------------------------------------------------------
    "  画面表示・見た目の設定
    " ------------------------------------------------------------------------------
    set number            " 行番号を表示
    set cursorline        " カーソル行をハイライト
    set showmatch         " 括弧入力時の対応する括弧を強調表示
    set list              " 不可視文字（タブや行末スペース）を可視化
    set listchars=tab:^\ ,trail:~,eol:↵  " 不可視文字の表示スタイル
    set wrap              " 長い行を折り返して表示
    set title             " 編集中のファイル名をウィンドウタイトルに表示
    syntax on             " コード構文のハイライトを有効化

    " ------------------------------------------------------------------------------
    "  インデント・タブの設定
    " ------------------------------------------------------------------------------
    set tabstop=4         " 画面上でタブ文字が占める幅
    set shiftwidth=4      " 自動インデントや << >> で移動する幅
    set softtabstop=4     " Tabキー押下時に挿入されるスペースの数
    set expandtab         " Tabキー押下時にタブ文字ではなくスペースを挿入
    set autoindent        " 改行時に前の行のインデントを継承
    set smartindent       " C言語風の構文に合わせて自動インデント

    " ------------------------------------------------------------------------------
    "  検索の設定
    " ------------------------------------------------------------------------------
    set ignorecase        " 検索時に大文字・小文字を区別しない
    set smartcase         " 検索パターンに大文字が含まれている場合は区別する
    set incsearch         " 検索文字列を入力中にリアルタイムでヒット表示（インクリメンタル検索）
    set hlsearch          " 検索結果をハイライト表示
    nnoremap <Esc><Esc> :nohlsearch<CR>  " [Esc] 2回押しで検索ハイライトを消去

    " ------------------------------------------------------------------------------
    "  編集・操作性の向上
    " ------------------------------------------------------------------------------
    set clipboard+=unnamedplus,unnamed " OSのクリップボードとレジスタを同期
    set backspace=indent,eol,start     " Backspaceでインデント・改行・挿入前文字を消去可能に
    set hidden            " 保存していないファイルがあっても別バッファを開けるようにする
    set updatetime=300    " レスポンス向上（デフォルト4000msから短縮）
    set wildmenu          " コマンドライン補完を強化（Tabで補完一覧表示）

    " ------------------------------------------------------------------------------
    "  バックアップ・ファイル処理
    " ------------------------------------------------------------------------------
    set nobackup          " バックアップファイル（~付きファイル）を作成しない
    set noswapfile        " スワップファイル（.swp）を作成しない
    set autoread          " 外部でファイルが変更された場合に自動再読み込み

## Dockerのインストール
### GPG登録
    curl \
      --proxy http://xxxxxxxxx \
      -fsSL https://download.docker.com/linux/ubuntu/gpg \
      -o docker.asc

### キー配置
    sudo install -m 0755 -d /etc/apt/keyrings
    sudo cp docker.asc /etc/apt/keyrings/docker.asc
    sudo chmod a+r /etc/apt/keyrings/docker/asc

### Dockerリポジトリ登録
    echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
      https://download.docker.com/linux/ubuntu \
      $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
      sudo tree /etc/apt/sources.list.d/docker.list > /dev/null

### Dockerインストール
    sudo apt update
    sudo apt install -y \
      docker-ce \
      docker-ce-cli \
      containerd.io \
      docker-buildx-plugin \
      docker-compose-plugin

### グループ追加（一般ユーザで実行できるようにする）
    sudo usermod -aG docker <ユーザ名>


# VirtualBoxの場合の設定
## Guest Addition のインストール
メニューからGuest Additionsのディスクを挿入し、マウント先のインストールスクリプト(.sh)をsudoで実行する。

## VirtualBoxでの共有フォルダ設定
デフォルトだとマウントしたディレクトリが一般ユーザでは書き込みできないため、グループ追加する。

    sudo usermod -aG vboxsf <ユーザ名>

