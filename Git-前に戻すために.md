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
![image](https://user-images.githubusercontent.com/61615289/94366129-e3ed0d00-0110-11eb-8ec6-519e361c524c.png)
