# 開発する日にやること

## 前提
* Windowsの人はGit bash, MacかLinuxの人はshellでこのローカルリポジトリの中に `cd` して作業します

## (0. リモートとローカルで差ができてしまっているときにfetch+rebaseする)

```console
git fetch --prune
```
```console
git rebase origin/main
```
## 1. 修正作業をする
VSCodeやIntelliJなどを使ったりしてコードを開発する。

## 2. ローカルにcommitする
commitしたいファイルを `git add` して:
```console
git add src/main/scala/Foo.scala
git add src/main/scala/hoge/Bar.scala
```

（逆に削除したいファイルは `git rm` する)

commitする
```console
git commit -m ""
```

## 3. pushする前位にリモートとローカルで差をなくすためにfetch+rebaseする
```console
git fetch --prune
```
```console
git rebase origin/main
```

## 4. pushする
```console
git push -f
```
初めてbranchをpushする場合はリモートにブランチがないので↑ではなく
```console
git push --set-upstream origin <ブランチ名>
```
とします。

## (5. ブラウザからgithubリモートリポジトリを確認)

