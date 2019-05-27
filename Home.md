# gitまわりの確認
### gitが入っているか
以下のコマンドでバージョンチェック
```
$ git --version
```
gitが入っていない場合以下のコマンドでインストール
```
$ brew install git
```
### gitの初期設定
以下のコマンドで設定を確認
```
$ git config --global --list
```
以下のコマンドにより設定可能
```
$ git config --global user.name "名前"
$ git config --global user.email "メールアドレス"
```
# リポジトリの作成
### GitHubからそのまま作成（リモートリポジトリ）
GitHubからそのまま作成することができる  
READMEも一緒に作成できる
### ローカルから作成（ローカルリポジトリ）
自分の場合は~/Documents/GitHub/以下に作成する  
まずフォルダを作成
```
$ mkdir git_practice
```
以下のいずれかのようにして「Gitのリポジトリを新たに作成」「既にあるリポジトリを再初期化」
```
$ cd git_practice
$ git init
```
```
$ git init git_practice
```
このコマンドが実行されると「.git」と名付けられたサブディレクトリが作成される  
そして、その中にobjects、refs/heads、refs/tagsとテンプレート・ファイルが置かれる   
このコマンドは同じリポジトリに対して再度実行されても安全で、上書きされることはない  
ちなみに、隠しファイルは以下のように「ls」に「-a」オプションで確認することができる  
```
$ ls -a
```