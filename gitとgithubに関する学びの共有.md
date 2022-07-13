# gitとgithubに関する学びの共有

## はじめにすること
* git init
  - .gitファイルの作成
* git clone (repo)


### +α
```
git clone --mirror <SOURCE_REPOSITORY_URL>
cd <REPOSITORY>
git push --mirror <DESTINATION_REPOSITORY_URL>
```

## ブランチ系
* git branch (branch)
  - gitのブランチを作成したり消したり確認したりできる。
* git switch (branch)
  - 最近出たよ。checkoutができること多すぎてブランチを変更するのは、switch。
* git checkout -b (branch)
### +α
* git branch -d 

## 更新
* git status
* git add
* git commit
* git commit -m
* git merge (branch)
### +α
* git log
* git reset
* git stash

## githubとの連携
* git push (repo) (branch)
* git pull (repo) (remote branch)
* git fetch
  - リモートブランチを引っ張る。
* git fork
  - クローンとほぼ同じ。プルリク可能・自分のgithubにリポジトリ作成可能、だから便利といえば便利。

### +α
* git push -u
  - デフォルトブランチにする。はじめのときだけ使おうね。
* git remote add (name) (repo)
* git remote set-url (name) (repo)

## 便利機能
* git diff
  - 差分を見よう。
* git grep
  - ファイル探せるよ。

## その他
origin について  
HEAD について