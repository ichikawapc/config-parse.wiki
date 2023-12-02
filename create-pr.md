# PR(プルリクエスト)つくるためにやること

## 1. 手元のmainブランチを最新にします
リモートの情報を取ってきます。
```console
git fetch --prune
```
mainブランチを最新にします。
```console
git switch main
git merge --ff
```

## 2. PR用のトピックブランチを最新にrebaseする

```console
git switch <ブランチ名>
```

リモートのリポジトリに更新があるかもしれないから取ってきます。
``` console
git rebase origin/main
```

## 3. 開発作業をしてcommitを繰り返します、そしてpushします

詳しくはこちら: https://github.com/ichikawapc/config-parse/wiki/daily

## 4. PRの作成

PR(プルリクエスト)はgitではなくgithubの機能です。
- ブラウザで https://github.com/ichikawapc/config-parse/ を確認
- 自分のブランチを確認
- 「Create Pull Request」 みたいなボタン(リンク?)が出ているのでそちらをクリック
- targetが `main` ブランチになっていることを確認
- Descriptionに次を書いてcreateします(<...>のところを自分の言葉で書いてね)
```md
<概要>

## 目的
<何のためにこの作業をしたか>

## 確認方法
<自分の確認方法とか確認結果のスクリーン画像とか>

## 関連 issue (ある場合は)
* https://github.com/ichikawapc/config-parse/issues/XXXX

```
- reviewers を `ringospoon` にします
