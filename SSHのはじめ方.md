## 目次
1. [警告](#警告)
1. [Windowsではじめる](#windowsではじめる)
1. [CentOSではじめる](#centosではじめる)
1. [Apache](#apache)
    1. [ファイルの公開方法](#ファイルの公開方法)
	1. [アクセスログとエラーログ](#アクセスログとエラーログ)
	1. [PHP](#php)
	1. [PHPからデータベースへアクセスする](#phpからデータベースへアクセスする)
1. [MySQL](#mysql)
    1. [ログイン方法](#ログイン方法)
	1. [データベース](#データベース)
1. [Git](#git)
    1. [Gitを使い始める前に](#gitを使い始める前に)
	1. [GitHubと連携する](#githubと連携する)

## 警告
実習用サーバは実際にインターネット上に公開されています。以下の点に十分な注意を払ってください。

1. パスワードは友人を含め絶対に他人に教えないでください。
    * 踏み台にされているなどセキュリティ上の懸念が発生した場合はアカウントを停止します
1. 法令に反する物、個人情報、一般通念上好ましくないと思われる情報は一切公開しないでください
    * 特に著作権について意識をしてください

また実習用サーバはクラス全員で使用します。以下は絶対に行わないでください。

1. 著しい負荷をかける行為 (落ちます)
    * 極端に短い間隔でリクエストしないでください
	  (最低でも3秒程度の間隔をあけてください)
1. 巨大なファイルの転送が発生する行為（他の人が利用できなくなります）

その他に不明な点がある場合は個別に質問してください。


## Windowsではじめる
### インストール
1. OpenSSHのWindows版を[ダウンロード](https://github.com/PowerShell/Win32-OpenSSH/releases)し、解凍する。
1. 解凍したファイルをCドライブ直下などに適当に設置する。
1. コントロールパネルで「環境変数」と検索し、「システム環境変数の編集」を選択  
![コンパネ](image/ssh_windows_1.png)
1. 画面下部にある「環境変数」ボタンをクリック  
![コンパネ](image/ssh_windows_2.png)
1. "Path"を選択し「編集」ボタンをクリック  
![コンパネ](image/ssh_windows_3.png)
1. 「新規」ボタンをクリックし、先ほどOpenSSHを設置したパスを記入、「OK」ボタンを押しこれまで開いたウィンドウをすべて閉じる  
![コンパネ](image/ssh_windows_4.png)

### 使い方
#### PowerShellの起動
スタートメニューなどからPowerShellを起動します。  
![PowerShell](image/ssh_windows_5.png)

文字コードをUTF-8にするため、最初に`chcp 65001`と打ち込む(これは毎回行ってください)

```shellsession
PS C:\Users\katsube> chcp 65001
```


#### ログイン
サーバにログインします。以下のようにコマンドをうち、パスワードを入力します。学籍番号の部分は自分の物に置き換えてください。

```shellsession
PS C:\Users\katsube> ssh G099A9999@neecbox.net
```

以下のようなメッセージが初回だけ表示されますので、`yes`と打ちます。

```shellsession
The authenticity of host 'neecbox.net (52.198.110.101)' can't be established.
ECDSA key fingerprint is SHA256:ZVKhsoePzfnCgZmQp0rwqEXCdTs0mW2QZuKl+dqjF2o.
Are you sure you want to continue connecting (yes/no)? yes
```

パスワードを聞かれるので入力します。

```shellsession
G099A9999@neecbox.net's password:
```

成功するとWelcomeメッセージが表示され、コマンドの入力を促す画面になります。

```shellsession
Last login: Sun Dec 16 15:30:32 2018 from dcm2-119-241-50-169.tky.mesh.ad.jp

       __|  __|_  )
       _|  (     /   Amazon Linux AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-ami/2018.03-release-notes/
[G099A9999@ip-172-26-15-107 ~]$
```

#### ログアウト
作業が終わったらログアウトします。

```shellsession
[G099A9999@ip-172-26-15-107 ~]$ exit
ログアウト
```


## CentOSではじめる
### インストール
すでにインストールされています。

### 使い方
#### Terminalの起動
授業中に行った通り、デスクトップにあるアイコンや、上部のメニューから起動します。文字コードは最初からUTF-8に設定されていますのでWinodwsのように変更を行う必要もありません。

#### ログイン
サーバにログインします。以下のようにコマンドをうち、パスワードを入力します。学籍番号の部分は自分の物に置き換えてください。

```shellsession
$ ssh G099A9999@neecbox.net
```

成功するとWelcomeメッセージが表示され、コマンドの入力を促す画面になります。

```shellsession
Last login: Sun Dec 16 15:30:32 2018 from dcm2-119-241-50-169.tky.mesh.ad.jp

       __|  __|_  )
       _|  (     /   Amazon Linux AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-ami/2018.03-release-notes/
[G099A9999@ip-172-26-15-107 ~]$
```

#### ログアウト
作業が終わったらログアウトします。

```shellsession
[G099A9999@ip-172-26-15-107 ~]$ exit
ログアウト
```

## Apache
### ファイルの公開方法
各自のホームディレクトリのhtdocs内にファイルを設置します。

```shellsession
[G099A9999@ip-172-26-15-107 ~]$ ls
htdocs  logs
```

例えば `htdocs` の下に `foo.html` を設置した場合、
`http://G099A9999.neecbox.net/foo.html`でアクセスすることができます。

### アクセスログとエラーログ
各自のホームディレクトリのlogs内にログが記録されます。Webサーバへアクセスがあった場合は`access_log.txt`に、PHPなどがエラーを吐いた場合は`error_log.txt`にそれぞれ記録が残ります。

```shellsession
[G099A9999@ip-172-26-15-107 ~]$ ls logs/
access_log.txt  error_log.txt
```

閲覧するには`cat`, `head`, `tail`, `grep`などのコマンドなどを利用します。量が多い場合はパイプなどをうまく利用しましょう。

### PHP
ファイルの拡張子を`.php`とするとPHPとして動かすことが可能です。逆に拡張子が異なる場合はPHPとして動きませんので注意してください。

### PHPからデータベースへアクセスする
授業中のサンプルがそのまま動きます。  
[https://gist.github.com/katsube/f47a6bb3b12b39d92d84d20955e633d8](https://gist.github.com/katsube/f47a6bb3b12b39d92d84d20955e633d8)

ただし、データベース名(`dbname`)やMySQLサーバへログインするためのアカウント情報は自分の物に書き換える必要があります。
```php
$dsn  = 'mysql:dbname=rpg;host=127.0.0.1';   //接続先
$user = 'root';         //MySQLのユーザーID
$pw   = 'H@chiouji1';   //MySQLのパスワード
```

## MySQL
### ログイン方法
MySQLのユーザー名とパスワードは、Linuxへログインする際のものと同じです。

```shellsession
[G099A9999@ip-172-26-15-107 ~]$ mysql -u G099A9999 -p
Enter password:
```

### データベース
データベース名は各自の「学籍番号」となっています。

```shellsession
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| G099A9999          |
+--------------------+
2 rows in set (0.00 sec)

mysql> use G099A9999;
Database changed
```

## Git
### Gitを使い始める前に
以下のようなコマンドを打って初期設定を行います。名前とメールアドレスの部分は必ず各自変更してください。

```shellsession
$ git config --global user.name 'Makito Katsube'
$ git config --global user.email 'katsubemakito@gmail.com'
$ git config --global push.default current
$ git config --global color.ui auto
```

### GitHubと連携する
GitHubのリポジトリ内にある「Clone or download」ボタンをクリック、`Use HTTPS`をクリックし、表示されたURLをメモします。
![GitHub](image/ssh_git_1.png)


設置したいディレクトリに移動し、`git clone`します。

```shellsession
$ cd htdocs/
$ git clone https://github.com/katsube/chat.git
```

GitHubへpushしたデータを新たに取ってきたい場合は、サーバにログインしリポジトリ内のディレクトリへ移動したあと`git pull`コマンドを打ちます。

```shellsession
$ cd htdocs/chat
$ git pull
```

#### 2段階認証の設定をしている場合
GitHubで2段階認証の設定をしている場合は、「Personal Access Token」が必要になります。以下のページにある「HTTPSでつないでいる場合」の項目を読んで設定を行ってください。
[https://blog.katsubemakito.net/articles/github-2factor-authentication](https://blog.katsubemakito.net/articles/github-2factor-authentication)
