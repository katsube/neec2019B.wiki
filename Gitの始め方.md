## 目次
1. [開発開始前に行う作業](#開発開始前に行う作業)
    1. [ユーザー情報の登録](#ユーザー情報の登録)
    1. [リポジトリの作成](#リポジトリの作成)
    1. [Cloneする](#cloneする)
1. [基本的な利用方法](#基本的な利用方法)
    1. [大まなか流れ](#大まなか流れ)
    1. [stageの状態を確認する](#stageの状態を確認する)
    1. [stageにファイルを追加する](#stageにファイルを追加する)
    1. [commitする](#commitする)
    1. [pushする](#pushする)
1. [よく使うGitの機能](#よく使うgitの機能)
    1. [stageの内容をリセットしたい](#stageの内容をリセットしたい)
    1. [ファイルを削除したい](#ファイルを削除したい)
    1. [ファイルを移動したい](#ファイルを移動したい)
    1. [ファイル名を変更したい](#ファイル名を変更したい)
    1. [変更を元に戻したい](#変更を元に戻したい)
    1. [変更内容を確認したい](#変更内容を確認したい)
    1. [変更履歴を確認したい](#変更履歴を確認したい)
    1. [commit内容を変更したい](#commit内容を変更したい)
    1. [作業ディレクトリを最新の状態にしたい](#作業ディレクトリを最新の状態にしたい)



## 開発開始前に行う作業

### ユーザー情報の登録
Gitを使い始める前にあなたが何者なのかを定義しておきましょう。この作業は環境ごとに一度だけ行えばOKです。

以下のコマンドを打ちます。シングルコーテーション内は自分の名前やメールアドレスなどに変更してください。GitHubのアカウントを作成している場合、メールアドレスは同じ物を使用すると良いでしょう。

```bash
$ git config --global user.name 'Makito Katsube'
$ git config --global user.email 'katsubemakito@gmail.com'
```

また同時に以下の2つのコマンドも打ちます（詳細はここでは割愛します）

```
$ git config --global push.default current
$ git config --global color.ui auto
```

成功しても特に何か表示がされるわけではありませんが、ホームディレクトリに `.gitconfig`というファイルが新たに作成されています。試しに覗いてみましょう。先ほど入力した内容が記録されていたでしょうか？

```bash
$ ls -la ~/.gitconfig
-rw-rw-r-- 1 neec neec 63  1月 14 17:28 /home/neec/.gitconfig

$ cat ~/.gitconfig 
[user]
	name = Makito Katsube
	email = katsubemakito@gmail.com
[push]
	default = current
[color]
	ui = auto
```


### リポジトリの作成
Gitがインストールされているか確認します。以下のコマンドを打ち、バージョン番号が表示されれば問題ありません。

```bash
$ git --version
git version 1.8.3.1
```

新しくディレクトリを作成し、そのディレクトリをリポジトリにします。`--bare`は最小限のファイルを保存する、`--shared`は複数人でこのリポジトリを更新する可能性がある場合に付加します。ディレクトリではありますが「リポジトリ」だとわかりやすくするために拡張子`.git`を付けておきましょう。

```bash
$ mkdir novel.git
$ cd novel.git
$ git init --bare --shared
Initialized empty shared Git repository in /home/neec/Desktop/novel.git/
```

本当にGitのリポジトリになったか念のため確認します。`ls -la`コマンドを打つなどしファイル一覧を表示してみましょう。以下のようなファイル群が作成されていれば成功です。

```bash
$ ls -la
合計 16
drwxrwsr-x  7 neec neec  111  1月 14 16:47 .
drwxr-xr-x. 3 neec neec   78  1月 14 16:46 ..
-rw-rw-r--  1 neec neec   23  1月 14 16:47 HEAD
drwxrwsr-x  2 neec neec    6  1月 14 16:47 branches
-rw-rw-r--  1 neec neec  126  1月 14 16:47 config
-rw-rw-r--  1 neec neec   73  1月 14 16:47 description
drwxrwsr-x  2 neec neec 4096  1月 14 16:47 hooks
drwxrwsr-x  2 neec neec   20  1月 14 16:47 info
drwxrwsr-x  4 neec neec   28  1月 14 16:47 objects
drwxrwsr-x  4 neec neec   29  1月 14 16:47 refs
```

### Cloneする
開発時にはリポジトリを**直接更新するのはNG**です。
通常はリポジトリの内容をまるっとコピーし、そのコピーを更新します。ある程度区切りの良いところで更新内容をリポジトリに反映するということを繰り返します。Gitではリポジトリの内容をコピーすることを『クローン』、コピーした内容のことを『作業ディレクトリ(ワーキングディレクトリ)』と呼びます。

以下の例は新しく`novel`ディレクトリを作成し、作業ディレクトリとしています。

```bash
$ mkdir novel
$ cd novel
$ git clone ../novel.git/ .
Cloning into '.'...
warning: You appear to have cloned an empty repository.
done.
```

ここで`ls -la`をしてみましょう。以下のように`.git`という名前のディレクリが作成されているのがわかります。この中はGitの管理情報が記録されていきます。Linuxではファイル(ディレクトリ)名の先頭に'.'が付く物は隠しファイルとして扱われますので、通常触ることはほとんどありません。Gitの作業ディレクトリか確認するための簡易的な手段として用います。

```bash
$ ls -la
合計 0
drwxrwxr-x  3 neec neec  17  1月 14 16:59 .
drwxr-xr-x. 4 neec neec  94  1月 14 16:59 ..
drwxrwxr-x  7 neec neec 111  1月 14 16:59 .git
```

## 基本的な利用方法
### 大まなか流れ

<pre>
1) ファイルを作成、更新  
  　↓  
2) 「ステージ」領域にファイルを追加  
  　↓  
3) 「ステージ」領域をcommit（作業内容の確定）
　　↓  
4) キリが良い？  
　　　[Y] リポジトリにpush  
　　　[N] 1)に戻る
</pre>


### stageの状態を確認する
Gitには『ステージ』という概念があります。

commitする前にどのファイルを対象とするか指定をする領域があり、この領域のことをステージと呼びます。commitした内容を変更することはあまり好ましいことではりません。本当にcommitして良い内容かステージで十分に確認を行いましょう。  
　※ステージ自体は作業ディレクリ内(の.git/内)にあります。

まずステージが現在どういう状態か確認するため`git status`コマンドを打ちます。

```bash
$ git status
# On branch master
#
# Initial commit
#
nothing to commit (create/copy files and use "git add" to track)
```

現状はまだファイルが何も存在しないため特別な情報は表示されません。ここで何でも良いのでファイルを作成し再度`git status`を打ってみます。

```bash
$ echo "Hello Git." > foo.txt
$ ls -la
合計 4
drwxrwxr-x  3 neec neec  31  1月 14 17:20 .
drwxr-xr-x. 4 neec neec  94  1月 14 16:59 ..
drwxrwxr-x  7 neec neec 111  1月 14 17:18 .git
-rw-rw-r--  1 neec neec  11  1月 14 17:20 foo.txt

$ git status
# On branch master
#
# Initial commit
#
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#
#	foo.txt
nothing added to commit but untracked files present (use "git add" to track)
```

先ほど追加した`foo.txt`が現れました。しかしまだこの状態ではステージに登録されていません。ステージに登録するためには明示的に指示をする必要があります。


### stageにファイルを追加する
ステージにファイルを追加するためには、`git add`コマンドを用います。先ほどと表示が変わったのがわかったでしょうか？

```bash
$ git add foo.txt
$ git status
# On branch master
#
# Initial commit
#
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#
#	new file:   foo.txt
#
```
これでステージ上に登録することができました。


### commitする
ここまでの開発内容を確定するための`commit`と呼ばれる作業を行います。`commit`は「区切り」「セーブポイント」のような物だと思ってください。commitを行うと番号のような物が発番されます。それを元に過去の履歴をたどったり、過去の状態に戻すことが可能になります。

```bash
$ git commit -m 'add foo.txt' foo.txt
[master (root-commit) 6f7f3bd] add foo.txt
 1 file changed, 1 insertion(+)
 create mode 100644 foo.txt
```

`commit`を行うとステージがリセットされ何も登録されていない状態に戻ります。

```bash
$ git status
# On branch master
nothing to commit, working directory clean
```


### pushする
最終的に`commit`した内容をリポジトリへ送信しましょう。送信するためのコマンドは`git push`です。

```bash
$ git push
Counting objects: 3, done.
Writing objects: 100% (3/3), 224 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To /home/neec/Desktop/novel.git
 * [new branch]      HEAD -> master
```

これで作業は一連の流れは完了です。
なお`commit`はリポジトリへ送信する前に複数回行い、まとえてpushしてもかまいません。通常リポジトリはサーバなどに置くことがほとんですが、オフライン環境で開発しオンラインになってからまとめて`push`するといったことが可能になります。


## よく使うGitの機能

### stageの内容をリセットしたい

```bash
$ git reset
```


### ファイルを削除したい

```bash
$ git rm foo.txt
```

### ファイルを移動したい

```bash
$ git mv foo.txt bar/
```


### ファイル名を変更したい

```bash
$ git mv foo.txt bar.txt
```


### 変更を元に戻したい

最後にcommitした内容に戻すことができます。

```bash
$ git checkout foo.txt
```

特定のcommitまで戻したい場合は「ハッシュ値」を指定します。ハッシュ値は`git log`で調べることができます。[変更履歴を確認したい](#変更履歴を確認したい)の項目を確認してください。

```bash
$ git checkout 6f7f3bdc8cd5dbb42f7f1decb7cd5034f7a5522c
```



### 変更内容を確認したい

最後にcommitした内容と比較することができます。  
　行頭に`+`がある行は追加  
　行頭に`-`がある行は削除  
を意味します。

```bash
$ echo 'My Name is M.Katsube' >> foo.txt

$ git diff foo.txt
diff --git a/foo.txt b/foo.txt
index 9f4d96d..bd56b66 100644
--- a/foo.txt
+++ b/foo.txt
@@ -1 +1,2 @@
 Hello Git
+My Name is M.Katsube
```

### 変更履歴を確認したい

```bash
$ git log
commit 6f7f3bdc8cd5dbb42f7f1decb7cd5034f7a5522c
Author: Makito Katsube <katsubemakito@gmail.com>
Date:   Sun Jan 14 17:34:16 2018 +0900

    add foo.txt
```

更新された内容(差分)も表示したい場合。

```bash
$ git log -p 6f7f3bdc8cd5dbb42f7f1decb7cd5034f7a5522c
commit 6f7f3bdc8cd5dbb42f7f1decb7cd5034f7a5522c
Author: Makito Katsube <katsubemakito@gmail.com>
Date:   Sun Jan 14 17:34:16 2018 +0900

    add foo.txt

diff --git a/foo.txt b/foo.txt
new file mode 100644
index 0000000..9f4d96d
--- /dev/null
+++ b/foo.txt
@@ -0,0 +1 @@
+Hello Git
```


`git log`だけだと開発が進むに連れすごい量のログが流れていくので制御する必要があります。ハイフン('-')に続けて数字を指定するとその件数だけ表示してくれます。

```bash
git log -2
```

その他にも次のような条件を使用することで、絞込を行うことができます。

| オプション |              説明                     |
| -------- | ------------------------------------- |
| --since, --after | 指定した日付/時刻以降のCommitDateのコミットのみに制限する |
| --until, --before | 指定した日付/時刻以前のCommitDateのコミットのみに制限する |
| --author | エントリが指定した文字列にマッチするコミットのみを表示する |
| --committer | エントリが指定した文字列にマッチするコミットのみを表示する |

※[公式サイト](https://git-scm.com/book/ja/v1/Git-%E3%81%AE%E5%9F%BA%E6%9C%AC-%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E5%B1%A5%E6%AD%B4%E3%81%AE%E9%96%B2%E8%A6%A7)より引用


### commit内容を変更したい

原則commitした内容を変更することは好ましくありません。修正した内容を再度commitしてください。

直前のcommitのコメント内容を変更する場合は以下のように打ちます。

```bash
$ git commit --amend
（エディターが起動するので編集する）
```

すでにpush済みの場合は以下のように再度pushします。`-f`は強制的に反映させるという意味です。ここからもイレギュラーな行動であることがわかると思います。

```
$ git push -f
```

### 作業ディレクトリを最新の状態にしたい
#### 更新がない場合
```bash
$ git pull
Already up-to-date.
```

#### 更新がある場合
```bash
$ git pull
remote: Counting objects: 3, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 3 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), done.
From https://github.com/katsube/testneec
   2ea1eb3..29e6bc9  master     -> origin/master
Updating 2ea1eb3..29e6bc9
Fast-forward
 foo.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 foo.txt
```