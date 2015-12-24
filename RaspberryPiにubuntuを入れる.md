RaspberryPiにubuntuをインストールしたときの、初期設定までの流れを記録します。
- ハードウェア: RaspberryPi 2 B
- OS: ubuntu 14.04.3 LTS (RaspberryPi用OSイメージを使用)


## 設定項目のリスト
0. RaspberryPi-ubuntuの起動まで
1. パッケージのアップグレード
1. openssh-serverのインストール
1. 日本語化設定


## RaspberryPi-ubuntuの起動まで
1. <https://wiki.ubuntu.com/ARM/RaspberryPi>から、osイメージをダウンロードし、win32diskimager等でmicroSDにイメージを書き込みます。
1. RaspberryPiにmicroSDを装着し、RaspberryPiを起動します。
1. 初期設定のユーザ/パスワードとして、下記が設定されているので、入力してログインします
```
ユーザ: ubuntu
パスワード: ubuntu
```


## パッケージのアップグレード
必要に応じて下記を実行します。
```
$ sudo apt-get update
$ sudo apt-get upgrade
```


## openssh-serverのインストール
RaspberryPiを外部からssh接続により遠隔操作するために、sshサーバをインストールします。  
インストールするには下記を実行します。
```
$ sudo apt-get update
$ sudo apt-get install openssh-server
```



## 日本語化設定
- デフォルトロケールの設定から記述していますが、日本語が文字化けするコンソールを使用する場合、デフォルトロケールの設定の前に、キーボードレイアウトとタイムゾーンを変更することをおすすめします。

#### デフォルトロケールの変更
下記のコマンドを実行する
```
$ sudo apt-get install language-pack-ja
$ sudo update-locale LANG=ja_JP.UTF8
```

#### キーボードレイアウトの変更
- 下記のコマンドを実行する    
```
$ sudo dpkg-reconfigure keyboard-configuration
```
- 設定画面が表示されれば、下記の順に選択してキーボードレイアウトを設定する。  
  `Generic 105-key (intl)PC`→`Japanese`→`Japanese`→`The default for the keyboard layout`→`No compose key`

#### タイムゾーンの変更
- 下記のコマンドを実行する
```
$ sudo dpkg-reconfigure tzdata
```
- 設定画面が表示されれば、下記の順に選択してタイムゾーンを設定する。
  `Asia`→`Tokyo`