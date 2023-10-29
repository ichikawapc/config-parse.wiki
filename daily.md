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

## 5. ブラウザからgithubリモートリポジトリを確認

ブラウザで https://github.com/ichikawapc/config-parse にアクセスして、「main ▽」のところを押して自分の作ったブランチが見つかればうまくいっています。

<img width="312" alt="スクリーンショット 0005-10-29 10 18 12" src="https://github.com/ichikawapc/config-parse/assets/116368810/91d8c2bd-be1d-4e08-940d-e6188f0cca73">
