`raspi-ubuntu-ssh.img`はraspberry pi対応のubuntuイメージを書き込み、
sshサーバーをインストールした状態のosイメージファイルです。  
このイメージを書き込んだSDカードをRaspberry Piに挿入することで、
自動的にIPを取得して、外部からssh接続を行うことができます。  
このディスクイメージは、初期状態から下記のコマンドを実行した状態とほぼ同等になります。
```
# apt-get update
# apt-get install openssh-server
```

この状態から、実際ファイルサーバー等として動作させるまでの方法をいくつか書き留めておきます。  
外部からssh接続を行う際に気をつけなければいけないのは、IPアドレスがDHCPにより自動的に取得されることです。固定IPにするには、下記のネットワーク設定等を行う必要があります。


## 基本設定

### ネットワーク設定
Raspberry Piに固定IPアドレスを設定します。
`/etc/network/interfaces`のeth0のあたりを下記のように書き換えます。
```/etc/network/interfaces
# 中略

# The primary network interface
allow-hotplug eth0
iface eth0 inet static
address 192.168.1.194
network 192.168.1.0
netmask 255.255.255.0
broadcast 192.168.1.255
gateway 192.168.1.1
dns-nameservers 192.168.1.1
```


### 言語設定
ここでは、デフォルトの言語、タイムゾーン、キーボードレイアウトの設定の変更を行います。ほぼssh接続しか行わない場合は、キーボードレイアウトの設定はあまり気にすることがないと思われます。

#### デフォルト言語の変更
下記コマンドをそれぞれ実行します。
```
$ sudo apt-get install language-pack-ja
$ sudo update-locale LANG=ja_JP.UTF-8
```

#### タイムゾーンの変更
下記コマンドを実行します。
```
$ sudo dpkg-reconfigure tzdata
```
画面が変わったら、キーボードの矢印キーを操作して   `Asia→Tokyo`の順に選択します。

#### キーボードレイアウトの変更
下記コマンドを実行します。
```
$ sudo dpgk-reconfigure keyboard-configuration
```
画面が変わったら、キーボードの矢印キーを操作して
`Generic 105-key (intl)PC→Japanese→Japanese→The default for the keyboard layout→No compose key`の順に選択します。


### マウントデバイスの設定

起動時に自動的にマウントするデバイスを設定します。
`/etc/fstab`を書き換えることで設定できます。
```/etc/fstab
proc            /proc           proc    defaults          0       0
/dev/mmcblk0p2  /               ext4    defaults,noatime  0       1
/dev/mmcblk0p1  /boot/firmware  vfat    defaults          0       2
UUID=065A38875A387591	/mnt/nas_hdd1	ntfs	defaults	0	0
```
各行にマウントするデバイスを設定します。それぞれの行の値は空白文字で区切られ、左からデバイス名,マウントポイント,ファイルシステム,オプション,dumpが必要か,起動時にfsckチェックが必要かを表しています。  
デバイス名は、デバイスファイル名の他にUUID,ラベル名で指定することができます。

### ソフトウェアのアップグレード
初期状態では、更新されていないソフトウェアが多くあります。以下のコマンドを実行して、ソフトウェアを最新の状態にします。
```
$ sudo apt-get update
$ sudo apt-get upgrade
```


## サーバー機能の設定

### ファイルサーバーの設定
sambaを導入しファイルサーバーをセットアップします。  
下記コマンドを実行します
```
$ sudo apt-get install samba
```
sambaが導入されたら、`/etc/samba/smb.conf`を編集してsambaの初期設定を行います

また、sambaのユーザーを追加するには下記のコマンドを順に実行します
```
$ sudo useradd <ユーザー名>
$ sudo passwd <ユーザー名>
$ sudo pdbedit -a -u <ユーザー名>
```

### dlnaサーバの設定
minidlnaを導入しメディアサーバをセットアップします。
下記コマンドを実行します
```
$ sudo apt-get install minidlna
```
minidlnaが導入されたら、`/etc/minidlna.conf`を編集して、minidlnaの初期設定を行います。


## HDD SPINDOWNの設定
初期設定では、接続されたハードディスクは自動的にスリープすることはありません。消費電力、静粛性の観点から、長時間HDDをスリープさせたいときは、hdpramを利用したシェすスクリプトを導入する方法があります。ここでは、シェルスクリプト`spindown`が用意されているものとして解説します。

- spindownを`/usr/local/bin`に移動させます。(実行権限のつけ忘れに注してください)
- `/etc/rc.local`の`exit 0`の手前に下記を追加します。
  ```
  /usr/local/bin/spindown &
  ```

これらの作業をする際は、実行権限の付与や、ログファイルの保存場所ディレクトリの作成などに注意してください。
