## 目次
1. [システム](#システム)
    1. [シャットダウン](#シャットダウン)
    1. [再起動](#再起動)
    1. [一時的に別ユーザーになる](#一時的に別ユーザーになる)
    1. [一時的にrootとしてコマンドを実行する](#一時的にrootとしてコマンドを実行する)
    1. [実行中のプロセスを表示](#実行中のプロセスを表示)
    1. [実行中のプロセスをリアルタイムに表示](#実行中のプロセスをリアルタイムに表示)
    1. [プロセスを強制的に終了](#プロセスを強制的に終了)
1. [ファイル](#ファイル)
    1. [一覧を表示](#ファイル一覧を表示)
    1. [コピー](#ファイルをコピー)
    1. [名称変更](#ファイル名を変更)
    1. [移動](#ファイルを移動)
    1. [削除](#ファイルを削除)
    1. [パーミション](#パーミション)
    1. [所有者](#所有者)
1. [ディレクトリ](#ディレクトリ)
    1. [カレントディレクトリを表示](#カレントディレクトリを表示)
    1. [カレントディレクトリを移動](#カレントディレクトリを移動)
    1. [ホームディレクトリへ移動](#ホームディレクトリへ移動)
    1. [作成](#ディレクトリを作成)
    1. [削除](#ディレクトリを削除)
    1. [名称変更](#ディレクトリの名称を変更)
    1. [移動](#ディレクトリを移動)
1. [検索](#検索)
    1. [ファイルの場所を検索](#ファイルの場所を検索)
    1. [ファイルの中身を検索](#ファイルの中身を検索)
    1. [コマンドの場所を検索](#コマンドの場所を検索)
1. [文字列処理](#文字列処理)
    1. [ファイルの内容を表示](#ファイルの内容を表示)
    1. [先頭を取り出す](#ファイルの先頭を取り出す)
    1. [終端を取り出す](#ファイルの終端を取り出す)
    1. [内容をソートする](#ファイルの内容をソートする)
    1. [重複する内容を削除する](#重複する内容を削除する)
    1. [重複する内容がいくつあるか数える](#重複する内容がいくつあるか数える)
    1. [一部分を取り出す](#一部分を取り出す)
    1. [置換する](#置換する)
1. [時間](#時間)
    1. [現在の時間を表示](#現在の時間を表示)
    1. [カレンダーを表示](#カレンダーを表示)

## システム
### シャットダウン
```bash
[neec@localhost ~]$ shutdown -h now
```

### 再起動
```bash
[neec@localhost ~]$ reboot
```
### 一時的に別ユーザーになる
```bash
[neec@localhost ~]$ su - (ユーザー名)
```
ユーザー名を省略した場合はrootになる。

### 一時的にrootとしてコマンドを実行する
```bash
[neec@localhost ~]$ ls /var/log/httpd/
ls: ディレクトリ /var/log/httpd/ を開くことが出来ません: 許可がありません

[neec@localhost ~]$ sudo ls /var/log/httpd/
[sudo] password for neec: 
access_log  access_log-20161016  error_log  error_log-20161016
```
`sudo`を先頭につけるとそのコマンドのみrootとして実行ができる。パスワードはrootのものではなく自分自身のパスワードを入力する。

### 実行中のプロセスを表示
```bash
[neec@localhost ~]$ ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         3  0.0  0.0      0     0 ?        S    00:09   0:03 [ksoftirqd/0]
root         7  0.0  0.0      0     0 ?        S    00:09   0:00 [migration/0]
(中略)
root      1406  0.0  0.3  83044  3192 ?        Ss   00:10   0:00 /usr/sbin/sshd -D
root      1433  0.0  0.1 126332  1600 ?        Ss   00:10   0:00 /usr/sbin/crond -n
mysql     1540  0.0 18.0 1119200 183400 ?      Sl   00:10   0:08 /usr/sbin/mysqld --daemonize --pid-file=/var/run/mys
(中略)
neec      6819  0.0  1.2 528016 12912 ?        Ssl  01:17   0:00 mate-session
root      9453  0.0  0.3 137952  3492 ?        Ss   02:49   0:00 /usr/libexec/fprintd
neec      9467  0.0  0.1 151032  1828 pts/0    R+   02:49   0:00 ps aux
```

### 実行中のプロセスをリアルタイムに表示
```bash
[neec@localhost ~]$ top
```
![top](image/linuxcom_top.png)

* `Shift+p`でCPU使用率の多いプロセス順に表示
* `Shift+m`でメモリ使用率の多いプロセス順に表示
* `q`キーで終了する

### プロセスを強制的に終了
```bash
[neec@localhost ~]$ kill (プロセス番号)
```
* `kill`してしばらく経っても死なない場合は `kill -9 (プロセス番号)`を打つ
* 他ユーザーのプロセスの場合は `sudo` をつける。


## ファイル
### ファイル一覧を表示
```bash
[neec@localhost ~]$ ls 
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos

[neec@localhost ~]$ ls -l
合計 0
drwxr-xr-x. 2 neec neec 66 10月  9 21:34 Desktop
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Documents
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Downloads
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Music
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Pictures
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Public
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Templates
drwxr-xr-x. 2 neec neec  6 10月  1  2016 Videos
```

### ファイルをコピー
```bash
[neec@localhost ~]$ cp foo1.txt foo2.txt
```

### ファイル名を変更
```bash
[neec@localhost ~]$ mv foo.txt bar.txt
```

### ファイルを移動
mvは名称変更だけではなくパスを記述すると、その場所へ移動させることもできる。
```bash
[neec@localhost ~]$ mv foo.txt /tmp/
```

### ファイルを削除
```bash
[neec@localhost ~]$ rm foo.txt
```

### パーミション
実行権の設定を行う。
```bash
[neec@localhost ~]$ ls -l foo.txt
-rw-rw-r-- 1 neec neec 53 10月 10 02:24 foo.txt

[neec@localhost ~]$ chmod 0755 foo.txt

[neec@localhost ~]$ ls -l foo.txt
-rwxr-xr-x 1 neec neec 53 10月 10 02:24 foo.txt
```

### 所有者
```bash
[neec@localhost ~]$ ls -l foo.txt
-rwxr-xr-x 1 neec neec 53 10月 10 02:24 foo.txt

[neec@localhost ~]$ sudo chown root:root foo.txt 
[sudo] password for neec: 

[neec@localhost ~]$ ls -l foo.txt 
-rwxr-xr-x 1 root root 53 10月 10 02:24 foo.txt
```

## ディレクトリ
### カレントディレクトリを表示
```bash
[neec@localhost ~]$ pwd
/home/neec
```

### カレントディレクトリを移動
```bash
[neec@localhost ~]$ cd /home
[neec@localhost home]$ pwd
/home
```

### ホームディレクトリへ移動
`cd /home/neec`などとしても良いが、チルダ(~)がホームディレクトリを意味する特別な文字になっている。
```bash
[neec@localhost home]$ cd ~
[neec@localhost ~]$
```

### ディレクトリを作成
```bash
[neec@localhost ~]$ mkdir foobar
[neec@localhost ~]$ ls
Desktop    Downloads  Pictures  Templates  foobar
Documents  Music      Public    Videos
```
`-p`オプションを用いると深い階層も一気に作成することもできる。

### ディレクトリを削除
```bash
[neec@localhost ~]$ rm -r foobar/
```

### ディレクトリの名称を変更
```bash
[neec@localhost ~]$ mv -r foobar1 foobar2
```

### ディレクトリを移動
mvは名称変更だけではなくパスを記述すると、その場所へ移動させることもできる。
```bash
[neec@localhost ~]$ mv -r foobar1 /tmp
[neec@localhost ~]$ ls /tmp
foobar1
```

## 検索
### ファイルの場所を検索
```bash
[neec@localhost ~]$ find ~/ -name memo.txt
/home/neec/Desktop/memo.txt
```

### ファイルの中身を検索
memo.txtの中身をphpという文字列で検索
```bash
[neec@localhost ~]$ grep php memo.txt 
	http://php.net/manual/ja/
	/etc/opt/remi/php71/php.ini
	/etc/opt/remi/php71/php.d
```
以下のように`-R`オプションとディレクトリを指定すると、その配下のファイルを全て検索する。
```bash
[neec@localhost ~]$ grep -R php /etc/opt/remi
/etc/opt/remi/php71/php.ini:; About php.ini   ;
(中略)
/etc/opt/remi/php71/php.ini:; For more information about mcrypt settings see http://php.net/mcrypt-module-open
```
grepは負荷が高まるコマンドの一つなので実際のサーバで実行させる際には十分に気をつける。

### コマンドの場所を検索
```bash
[neec@localhost ~]$ which php
/usr/bin/php
```

## 文字列処理
### ファイルの内容を表示
```bash
[neec@localhost ~]$ cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
```

### ファイルの先頭を取り出す
オプションで取り出す行数を指定できる。未指定の場合は10行。
```bash
[neec@localhost Desktop]$ head -5 memo.txt
■モバイルプログラミング2/モバイルプログラミング実習2

------------------------
◯資料
------------------------
```

### ファイルの終端を取り出す
オプションで取り出す行数を指定できる。未指定の場合は10行。
```bash
[neec@localhost Desktop]$ tail -5 memo.txt

	sudo systemctl set-default graphical.target
・CUIログインに切り替え(RunLevel3)
	sudo systemctl set-default multi-user.target
```

### ファイルの内容をソートする
```bash
[neec@localhost ~]$ cat foo.txt 
5
3
2
9
1
[neec@localhost ~]$ sort foo.txt 
1
2
3
5
9
```
上記のファイルの中身はすべて数字だが「文字列」としてソートされる。数値としてソートを行いたい場合は`-n`オプションを使用する。

### 重複する内容を削除する
```bash
[neec@localhost ~]$ cat foo.txt
aaa
aaa
aaa
[neec@localhost ~]$ uniq foo.txt 
aaa
```

### 重複する内容がいくつあるか数える
```bash
[neec@localhost ~]$ cat foo.txt
aaa
aaa
aaa
[neec@localhost ~]$ uniq -c foo.txt 
      3 aaa
```
sortコマンドと同時に使用すると簡単にランキングが作成できる。

### 一部分を取り出す
```bash
[neec@localhost ~]$ cat foo.txt 
1,foo,2017-10-01
2,bar,2017-10-02
3,hoge,2017-10-03

[neec@localhost ~]$ cut -f 2,3 -d',' foo.txt 
foo,2017-10-01
bar,2017-10-02
hoge,2017-10-03
```
* 区切り文字はカンマ(,)、2列目と3列目を取り出す。区切り文字が未指定の場合はタブ(\t)がデフォルト。  
* `cut -b30 foo.txt`とした場合、先頭から30byteを取り出す。

### 置換する
```bash
[neec@localhost ~]$ cat foo.txt 
1,foo,2017-10-01
2,bar,2017-10-02
3,hoge,2017-10-03

[neec@localhost ~]$ sed s/2017/2018/ foo.txt 
1,foo,2018-10-01
2,bar,2018-10-02
3,hoge,2018-10-03
```
* sedは各行で最初に見つかった文字列しか置換しない。もしすべて置換したい場合は`sed s/2017/2018/g`のように`g`フラグを付ける。
* 正規表現も使用できる

## 時間
### 現在の時間を表示
```bash
[neec@localhost ~]$ date
2017年 10月 10日 火曜日 02:01:19 JST
[neec@localhost ~]$ date -u
2017年 10月  9日 月曜日 17:01:50 UTC
[neec@localhost ~]$ date "+%Y/%m/%d %H:%M:%S"
2017/10/10 02:01:46
```

### カレンダーを表示
```bash
[neec@localhost ~]$ cal
      10月 2017     
日 月 火 水 木 金 土
 1  2  3  4  5  6  7
 8  9 10 11 12 13 14
15 16 17 18 19 20 21
22 23 24 25 26 27 28
29 30 31

[neec@localhost ~]$ cal 12 2031
      12月 2031     
日 月 火 水 木 金 土
    1  2  3  4  5  6
 7  8  9 10 11 12 13
14 15 16 17 18 19 20
21 22 23 24 25 26 27
28 29 30 31

[neec@localhost ~]$ cal 2017
                               2017                               

         1月                    2月                    3月        
日 月 火 水 木 金 土   日 月 火 水 木 金 土   日 月 火 水 木 金 土
 1  2  3  4  5  6  7             1  2  3  4             1  2  3  4
 8  9 10 11 12 13 14    5  6  7  8  9 10 11    5  6  7  8  9 10 11
15 16 17 18 19 20 21   12 13 14 15 16 17 18   12 13 14 15 16 17 18
22 23 24 25 26 27 28   19 20 21 22 23 24 25   19 20 21 22 23 24 25
29 30 31               26 27 28               26 27 28 29 30 31

(中略)
        10月                   11月                   12月        
日 月 火 水 木 金 土   日 月 火 水 木 金 土   日 月 火 水 木 金 土
 1  2  3  4  5  6  7             1  2  3  4                   1  2
 8  9 10 11 12 13 14    5  6  7  8  9 10 11    3  4  5  6  7  8  9
15 16 17 18 19 20 21   12 13 14 15 16 17 18   10 11 12 13 14 15 16
22 23 24 25 26 27 28   19 20 21 22 23 24 25   17 18 19 20 21 22 23
29 30 31               26 27 28 29 30         24 25 26 27 28 29 30
                                              31
