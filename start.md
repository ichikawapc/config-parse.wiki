# 初めて開発に参加する人がやること

## 前提
* githubのアカウント作成、ichikawapcへ参加
* githubにssh鍵の登録
* 手元のPCにgitをインストール

## このプロジェクトの開発のために最初にやること

### 1. リモートリポジトリをローカルにcloneする
リモートにあるリポジトリのクローンとしてこのプロジェクトディレクトリ(フォルダ)を自分のPCの中に複製します。
![gitclone](https://github.com/ichikawapc/config-parse/assets/116368810/9eee8226-807a-4d99-b0e1-8c676e699ece)


Windowsの人は GitBash, MacとLinuxの人はシェルで好きな作業ディレクトリへ移動して、次を実行。

```console
git clone git@github.com:ichikawapc/config-parse.git
```
今いる場所に `config-parse/` という名前のディレクトリが作成されて、このプロジェクトの内容がローカルリポジトリとして複製されます( `ls config-parse/` で確認できます) 。

以下より このプロジェクトのためのgit操作は `config-parse/` ディレクトリで行います。
```console
cd config-parse/
```

### 2. 自分用の新しいブランチをローカルに作成、ブランチの切り替え

PR(プルリクエスト)というものをつくるために、作業用のブランチを作ります。
ブランチ名はなんでもよいです。例えば `hogehoge` という名前のブランチを作成したかったら、

```
git branch hogehoge
```

(`git branch` でブランチ一覧を確認できます)

その上で、今作ったbranchを見るようにブランチの移動をします。

![switch2](https://github.com/ichikawapc/config-parse/assets/116368810/b405b422-0774-4812-a213-2d617ea74116)


```
git switch hogehoge
```
(`git checkout` は古いやり方だけどそっちでもいいよ)
https://github.com/ichikawapc/config-parse/wiki/_new

このブランチはPRがmergeされるまでの一時的な作業用ブランチです。(トピックブランチと呼びます)
mergeされたら削除しましょう。そして新しい開発作業のために新しいブランチをまたつくりましょう。

## トラブルシューティング
(TODO)

## 次やること
* [開発作業する日にやること](daily)
* [PR(プルリクエスト)つくるためにやること](create-pr)
