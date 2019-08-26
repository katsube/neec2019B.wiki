## 目次
1. [はじめにすること](#はじめにすること)
    1. [GitHubのアカウント作成](#githubのアカウント作成)
    1. [GitHub上にリポジトリを作成](#github上にリポジトリを作成)
    1. [ローカル環境の準備](#ローカル環境の準備)
    1. [GitHubからCloneする](#githubからcloneする)
1. [複数人で開発を行う](#複数人で開発を行う)
    1. [Collaboratorsに追加する](#collaboratorsに追加する)
    1. [他者の更新内容を取得する](#他者の更新内容を取得する)

## はじめにすること

### GitHubのアカウント作成
※割愛

### GitHub上にリポジトリを作成
GitHubにログイン後、[トップページ](https://github.com/)を訪れると画面右側に「New repository」という名前の緑色のボタンがあるのでクリック。  
![GitHub1](image/github_newrepos1.png)  


必要事項を入力し、「Create repository」ボタンをクリック。

* `Repository name`には任意の文字列を半角英数字で。
* `Description`には説明文を入力します。任意なので後でもOK。
* `Public`を選択。インタネット上に公開されます。課金すると非公開にもできます。

![GitHub2](image/github_newrepos2.png)  

画面が切り替わり、以下のような表示がされれば成功です。これで空っぽのリポジトリが作成されました。この画面の内容はこの後利用するので閉じずにこのまま残しておきます。
![GitHub3](image/github_newrepos3.png)  


### ローカル環境の準備
####  プロキシサーバ
学校の教室からGitHubへ接続するにはプロキシサーバを通す必要があるため、以下のコマンドを打ちます。

```bash
$ git config --global http.proxy http://cache9.hac.neec.ac.jp:8080
$ git config --global https.proxy http://cache9.hac.neec.ac.jp:8080

$ cat ~/.gitconfig
[user]
	name = Makito Katsube
	email = katsubemakito@gmail.com
[push]
	default = current
[color]
	ui = auto
[http]
	proxy = http://cache9.hac.neec.ac.jp:8080
[https]
	proxy = http://cache9.hac.neec.ac.jp:8080
```

他の教室から接続する場合はプロキシサーバのアドレス(URL)が変わります。  
自宅などプロキシサーバを通す必要がない環境から接続する場合は以下のコマンドを実行し設定を削除してください。

```bash
$ git config --global --unset http.proxy
$ git config --global --unset https.proxy

$ cat ~/.gitconfig 
[user]
	name = Makito Katsube
	email = katsubemakito@gmail.com
[push]
	default = current
[color]
	ui = auto
[http]
[https]
```

####  認証
この後GitHubのIDとパスワードを入力するのですが、初期状態だと`git push/pull`する度に毎回入力する必要があります。さすがに面倒なので省力化します。

```bash
$ git config --global credential.helper 'cache --timeout=36000'

$ cat ~/.gitconfig 
(中略)
[credential]
	helper = cache --timeout=36000
```

上記コマンドを打つと10時間の間、メモリ上に認証情報をキャッシュします。再起動するなどメモリ上から消えると再度入力する必要があります。


### GitHubからCloneする
最初に作業ディレクトリにするディレクトリを新規で作成します。GitHubのリポジトリ名と合わせて置くのが良いでしょう。
```bash
$ mkdir testneec
$ cd testneec
```

GitHubでリポジトリを作成した画面に表示された以下の内容を打ち込んでいきます。ユーザー名とリポジトリ名の部分は自分が入力した内容に置き換えてください。  
![GitHub4](image/github_newrepos4.png)  

```bash
$ echo "# testneec" >> README.md
$ git init
$ git add README.md
$ git commit -m "first commit"
$ git remote add origin https://github.com/katsube/testneec.git
$ git push -u origin master
```

最後の `git push` を行うとIDとパスワードの入力を求められるので登録時に設定した物を入力します。Linuxでは伝統的にパスワードを入力しても画面上には表示されませんが、実際には入力されています。

```bash
$ git push -u origin master
Username for 'https://github.com': katsube
Password for 'https://katsube@github.com': 
Counting objects: 3, done.
Writing objects: 100% (3/3), 225 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://github.com/katsube/testneec.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.
```

これでGitHub上のリポジトリと、ローカルの作業ディレクトリの連携が完了しました。GitHubのリポジトリのページを再読み込みしてみてください。以下のように表示が変わっていれば成功です。  
![GitHub5](image/github_newrepos5.png)  


## 複数人で開発を行う
### Collaboratorsに追加する
誰のリポジトリを共有するか決めます。  
共有することになった人は次の操作を行います。

GitHubのリポジトリのトップページにある「Settings」タグをクリック  
![GitHub TeamDev1](image/github_teamdev1.png)  


ID/パスワードを入力後に左側のメニューにある「Collaborators」をクリック  
![GitHub TeamDev2](image/github_teamdev2.png)  

`Search by username, full name or email address`と表示されているテキストボックス内に追加したいユーザー名やメールアドレスを入力し「Add collaborator」ボタンをクリック、画面の指示に従います。  
![GitHub TeamDev3](image/github_teamdev3.png)  


### 他者の更新内容を取得する
作業ディレクトリを最新の状態にするには、`git pull`コマンドを使用します。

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