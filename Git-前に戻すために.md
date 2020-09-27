活用するコマンドは
```
git restore
```

を活用<br>
<br>
以下手順を記述
<br>
<h1>まず初めに</h1>

```
git status
```

を実行<br>
<br>
これは特定の一覧を出すコマンド<br>
・git add されているけど、git commit されていないファイルの一覧<br>
・編集/変更/削除されているけど、まだ git add されていないファイルの一覧<br>
・Git管理されていない、かつ.ignoreで管理対象にもされていないものの一覧<br>
<br>
実行したら下記のように表示される。<br>
（下図は編集/変更/削除を行った時のもの）<br>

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

<h3>この時、変更を戻したかったのは、下記の二つのファイル</h3>

```
modified:   db/migrate/20200906114220_create_users.rb
deleted:    db/migrate/20200906114733_add_del_flg_to_users.rb
```

<h1>次に</h1>

特定のファイルのみ変更前に戻したい場合は、
```
git restore ファイルディレクトリ
```

を行う。<br>
上記の場合だったら、<br>

```
git restore db/migrate/20200906114733_add_del_flg_to_users.rb
```
といった感じに行う。<br>
<br>
すべての場合は

```
git restore .
```

と記述。<br>
<br>
<h1>最後に</h1>

確認として、

```
git status
```

を実行。<br>

期待通りの動作ができて入れば問題なし。<br>

以下参照<br>

[【Git】あなたが知らない新コマンドswitch/restoreの世界にご招待](https://qiita.com/rebi/items/5a23f8cf904271bb5452)
<br>
[git status -s でちょっと幸せになれる](https://qiita.com/tommy_aka_jps/items/af536a7c20747f99aa42)