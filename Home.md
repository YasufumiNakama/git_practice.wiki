# gitまわりの確認
## gitが入っているか
以下のコマンドでバージョンチェック
```
$ git --version
```
gitが入っていない場合以下のコマンドでインストール
```
$ brew install git
```
## gitの設定
以下のコマンドで設定を確認
```
$ git config --global --list
```
以下のコマンドにより設定可能
```
$ git config --global user.name "名前"
$ git config --global user.email "メールアドレス"
```
## gitのhelp
gitのコマンドでわからないことがあった場合以下のコマンドで確認可能  
```
$ git help <command>
```
# リポジトリの作成 
リポジトリなどの概念は以下のURLからあらかじめ確認しておきましょう  
https://qiita.com/kyoyyy/items/161b6905f45bee2efe21   
## リモートリポジトリの作成  
GitHubからそのまま作成することができる    
READMEも一緒に作成できる  
## ローカルリポジトリの作成  
### 作業ディレクトリの作成   
自分の場合は~/Documents/GitHub/以下に作成する  
まずフォルダを作成
```
$ mkdir git_practice
```
以下のいずれかのようにして「Gitのリポジトリを新たに作成」「既にあるリポジトリを再初期化」
```
$ cd git_practice
$ git init
Initialized empty Git repository in /Users/nakamayasufumi/Documents/GitHub/git_practice/.git/
```
```
$ git init git_practice
Initialized empty Git repository in /Users/nakamayasufumi/Documents/GitHub/git_practice/.git/
```
このコマンドが実行されると.gitと名付けられたサブディレクトリが作成される  
そして、その中にobjects、refs/heads、refs/tagsとテンプレート・ファイルが置かれる   
このコマンドは同じリポジトリに対して再度実行されても安全で、上書きされることはない  
ちなみに、隠しファイルは以下のようにlsに-aオプションで確認することができる  
```
$ ls -a
.	..	.git
```
### ファイルの作成     
ここでは例としてviエディタを使ってファイルを作成する   
```
$ vi hello.txt
```
viコマンド（vimコマンド）については以下を参照  
https://qiita.com/TD3P/items/0510bee10bcfd88afeee  
ファイルを編集したらcatコマンドで確認する  
```
$ cat hello.txt
hello
```
### Add（ステージング） 
git statusコマンドでステータスを確認する  
```
$ git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	hello.txt

nothing added to commit but untracked files present (use "git add" to track)
```
この段階では、ファイルは作成されたがローカルリポジトリでこのファイルはUntrackedの状態    
よってまずこの編集（今回はhello.txt）をローカルリポジトリに含めて管理する（ステージング）ためのコマンドを実行する  
```
$ git add hello.txt 
$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

	new file:   hello.txt
```
hello.txtが管理対象となったことがわかる  
ちなみにメッセージに書いてあるように管理対象から外す（unstage）には以下のコマンドを実行すれば良い  
--cachedオプションをつけないと、ファイルごと削除してしまうので注意  
```
$ git rm --cached <file>...
rm <file>...
```
### Commit  
管理対象となったファイルは以下のコマンドでコミットできます  
-mオプションでコミットメッセージを残すことができます  
何の変更を行ったかわかるようにコミットメッセージは必ず残すようにします  
```
$ git commit -m "initial commit"
[master (root-commit) 1d60ab4] initial commit
 1 file changed, 1 insertion(+)
 create mode 100644 hello.txt
```
以下のコマンドでログを確認できます  
```
$ git log
commit 1d60ab49c22423056ad316dbdb00c520c53487d0 (HEAD -> master)
Author: YasufumiNakama <mail adress>
Date:   Fri Jun 7 14:16:18 2019 +0900

    initial commit
```
ちなみにこの時点でのステータスは以下の通り  
```
$ git status
On branch master
nothing to commit, working tree clean
```
以上は自分のPCの中（ローカルリポジトリ）での操作になります  
そこでサーバー上のリポジトリ（リモートリポジトリ）に自分のPC（ローカルリポジトリ）で作成したデータを保存します  
# ローカルリポジトリをリモートリポジトリに反映  
## リモートリポジトリの指定  
作業ディレクトリから反映先のリモートリポジトリを以下のコマンドのようにして指定します  
下記はoriginという名前で登録しています  
```
$ git remote add origin https://github.com/YasufumiNakama/git_practice.git
```
以下のコマンドで反映先のリモートリポジトリを確認できます  
```
$ git remote -v
origin	https://github.com/YasufumiNakama/git_practice.git (fetch)
origin	https://github.com/YasufumiNakama/git_practice.git (push)
```
## Push 
ローカルリポジトリの変更をリモートリポジトリに反映させます  
以下のコマンドでoriginのmasterブランチにコミットの内容を反映できます  
```
$ git push origin master
To https://github.com/YasufumiNakama/git_practice.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'https://github.com/YasufumiNakama/git_practice.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```
できませんでした  
リモートリポジトリを作成するときにREADME.mdも作成してそれをローカルリポジトリに反映していなかったので  
the remote contains work that you do not have locally  
と怒られています  
同じような方がいらっしゃいますね  
https://qiita.com/takanatsu/items/fc89de9bd11148da1438  
以下のコマンドでリモートリポジトリの変更履歴をローカルリポジトリに反映させましょう  
ちなみにエラーメッセージにあるようにgit pullを使っても拒否されてしまいます  
```
$ git pull origin master
warning: no common commits
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), done.
From https://github.com/YasufumiNakama/git_practice
 * branch            master     -> FETCH_HEAD
 * [new branch]      master     -> origin/master
fatal: refusing to merge unrelated histories
```
なので以下のように--allow-unrelated-historiesを使うようにします  
pullはfetchとmergeを組み合わせたコマンドなので、--allow-unrelated-historiesを使うためにpullをfetchとmergeに分けて実行しましょう  
```
$ git fetch
$ git merge --allow-unrelated-histories origin/master
$ ls
README.md	hello.txt
```
リモートリポジトリにあったREADME.mdが無事ローカルリポジトリに反映されました  
ということであらためてローカルリポジトリの変更をリモートリポジトリに反映しましょう    
```
$ git add .
$ git status
On branch master
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:

	new file:   README.md

$ git commit -m "initial commit"
[master 339f921] initial commit
$ git log
commit 339f921e3b0f78d3d47e466c7c9c9eda138aa749 (HEAD -> master)
Merge: 1d60ab4 d038059
Author: YasufumiNakama <mail adress>
Date:   Fri Jun 7 22:07:15 2019 +0900

    initial commit

commit 1d60ab49c22423056ad316dbdb00c520c53487d0
Author: YasufumiNakama <mail adress>
Date:   Fri Jun 7 14:16:18 2019 +0900

    initial commit

commit d038059b129eb1243da047f54f0db894addeb295 (origin/master)
Author: Yasufumi Nakama <40639636+YasufumiNakama@users.noreply.github.com>
Date:   Fri May 10 11:24:07 2019 +0900

    Initial commit

$ git push origin master
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (5/5), 495 bytes | 247.00 KiB/s, done.
Total 5 (delta 0), reused 0 (delta 0)
To https://github.com/YasufumiNakama/git_practice.git
   d038059..339f921  master -> master
```
