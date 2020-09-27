活用するコマンドは
```
git restore
```

を活用

以下手順を記述

<h1>まず初めに</h1>

```
git status
```

を実行

これは特定の一覧を出すコマンド
・git add されているけど、git commit されていないファイルの一覧
・編集/変更/削除されているけど、まだ git add されていないファイルの一覧
・Git管理されていない、かつ.ignoreで管理対象にもされていないものの一覧

実行したら下記のように表示される。<br>
（下図は編集/変更/削除を行った時のもの）
```
$ git status
On branch master
Your branch is up to date with 'origin/master'.

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   app/controllers/freewords_controller.rb
        modified:   app/views/users/show.html.erb
        modified:   db/migrate/20200906114220_create_users.rb
        deleted:    db/migrate/20200906114733_add_del_flg_to_users.rb

no changes added to commit (use "git add" and/or "git commit -a")
```
![無題_2](https://user-images.githubusercontent.com/61615289/94366170-2c0c2f80-0111-11eb-890d-b789503164e5.png)

<h2>この時、変更を戻したかったのは、下記の二つのファイル</h2>

```
modified:   db/migrate/20200906114220_create_users.rb
deleted:    db/migrate/20200906114733_add_del_flg_to_users.rb
```