## 目次
1. [起動方法](#起動方法)
    1. [起動状況を確認する](#起動状況を確認する)
    1. [起動する](#起動する)
1. [ブラウザからWebサーバへアクセス](#ブラウザからwebサーバへアクセス)
    1. [ファイルの設置](#ファイルの設置)
    1. [ブラウザの起動](#ブラウザの起動)
    1. [ブラウザからサーバへアクセス](#ブラウザからサーバへアクセス)
1. [WindowsからLinux上のApacheへアクセス](#windowsからlinux上のapacheへアクセス)
    1. [準備](#準備)
    1. [アクセス](#アクセス)
    1. [注意点](#注意点)

## 起動方法
### 起動状況を確認する
```bash
[neec@localhost ~]$ sudo systemctl status httpd.service
[sudo] password for neec: 
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; disabled; vendor preset: disabled)
   Active: inactive (dead)
     Docs: man:httpd(8)
           man:apachectl(8)
```
Activeの項目が`inactive (dead)`となっている場合は起動していない。

### 起動する
以下のコマンドを実行しても特に結果は表示されない。何らかの問題が発生した場合にのみメッセージが表示される。
```bash
[neec@localhost ~]$ sudo systemctl start httpd.service
```

念のため起動したか先ほどのコマンドを実行して確認する。Activeの項目が`active (running)`となっており無事起動できた。
```bash
[neec@localhost ~]$ sudo systemctl status httpd.service
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; disabled; vendor preset: disabled)
   Active: active (running) since 火 2017-10-10 20:14:31 JST; 7s ago
     Docs: man:httpd(8)
           man:apachectl(8)
 Main PID: 10129 (httpd)
   Status: "Processing requests..."
   CGroup: /system.slice/httpd.service
           ├─10129 /usr/sbin/httpd -DFOREGROUND
           ├─10180 /usr/sbin/httpd -DFOREGROUND
           ├─10182 /usr/sbin/httpd -DFOREGROUND
           ├─10183 /usr/sbin/httpd -DFOREGROUND
           ├─10184 /usr/sbin/httpd -DFOREGROUND
           └─10186 /usr/sbin/httpd -DFOREGROUND
```

`ps`コマンドを使用しプロセスが存在するかでも起動状況を確認できる。`top`コマンドを使用しても良い。
```bash
[neec@localhost ~]$ ps aux | grep httpd
root     10129  0.2  1.5 384036 15684 ?        Ss   20:14   0:00 /usr/sbin/httpd -DFOREGROUND
apache   10180  0.0  0.8 386120  9040 ?        S    20:14   0:00 /usr/sbin/httpd -DFOREGROUND
apache   10182  0.0  0.8 386120  9040 ?        S    20:14   0:00 /usr/sbin/httpd -DFOREGROUND
apache   10183  0.0  0.8 386120  9040 ?        S    20:14   0:00 /usr/sbin/httpd -DFOREGROUND
apache   10184  0.0  0.8 386120  9040 ?        S    20:14   0:00 /usr/sbin/httpd -DFOREGROUND
apache   10186  0.0  0.8 386120  9040 ?        S    20:14   0:00 /usr/sbin/httpd -DFOREGROUND
neec     10273  0.0  0.0 112664   980 pts/0    R+   20:18   0:00 grep --color=auto httpd
```

## ブラウザからWebサーバへアクセス
### ファイルの設置
ブラウザ経由でアクセスさせたいファイルは `/var/www/html` の下に設置する。  
![ドキュメントルート](image/apache_docroot1.png)

* /var/www/htmlの下にディレクトリ(フォルダ)を作成しても良い
* ここでは `index.html` という名前のファイルを設置。内容は何でも良いが以下のようにした。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello</title>
</head>
<body>
  <h1>Hello Apache</h1>
</body>
</html>
```

### ブラウザの起動
CentOS上でブラウザ(FireFox)を起動する。デスクトップ上にあるアイコンをクリックする。  
![ドキュメントルート](image/apache_docroot2.png)

### ブラウザからサーバへアクセス
ブラウザのURL入力欄に `http://localhost/index.html` と入力しEnterキーを押す。  
![ドキュメントルート](image/apache_docroot3.png)

* `/var/www/html/index.html`を編集し、ブラウザを再読込し内容が変化するか確認する。
* `/var/www/html/`をドキュメントルートと呼ぶ

## WindowsからLinux上のApacheへアクセス
### 準備
1. `ip a`コマンドを実行し、`enp0s8`のIPアドレスをメモする。以下の例なら`192.168.56.101`

```bash
[neec@localhost ~]$ ip a
(中略)
3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 08:00:27:e0:26:c6 brd ff:ff:ff:ff:ff:ff
    inet 192.168.56.101/24 brd 192.168.56.255 scope global dynamic enp0s8
       valid_lft 893sec preferred_lft 893sec
    inet6 fe80::a00:27ff:fee0:26c6/64 scope link 
       valid_lft forever preferred_lft forever
```

1. VMを終了(シャットダウン)する  
![終了](image/usage_login2.png)
    * サスペンドではなく必ず終了すること。
1. VirtualBoxのVM設定にて「ネットワーク」→「アダプター1」とたどり、「高度」をクリック。さらに「ポートフォワーディング」ボタンをクリック。  
![ポートフォワーディング](image/apache_portfor1.png)
1. 画面右にある「＋」ボタンをクリックし、次のように入力。
    * 名前 `http` (この項目は何でも良い)
    * プロトコル `tcp`
    * ホストIP `127.0.0.1`
    * ホストポート `8080`
    * ゲストIP `(先ほどメモしたIPアドレス)`
    * ゲストポート `80`  
![ポートフォワーディング](image/apache_portfor2.png)
1. 「OK」ボタンをクリックしウィンドウを閉じる

### アクセス
1. VM(CentOS7-neec)を起動、Apacheを立ち上げるところまで行う
1. Windows側のブラウザを起動し、`http://127.0.0.1:8080/index.html` へアクセスする  
![ポートフォワーディング](image/apache_portfor3.png)
1. CentOS内と同じ物が表示されれば成功

### 注意点
* この手法ではCentOS側のIPアドレスが固定されていないため時間が経過すると変化する場合がある。
* アクセスできなくなった場合は、再度IPアドレスを調べてポートフォワーディングの設定を行うか、ここでは取り上げないが固定IPアドレスの設定を行うことで解決する。