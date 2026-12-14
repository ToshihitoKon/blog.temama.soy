---
title: 関わっているPRとIssueの動きをターミナルで眺める gh-timeline を作った
date: 2026-12-14
slug: gh-timeline
kind: page
draft: false
---

記事更新時のバージョン: [v0.8.0](https://github.com/ToshihitoKon/gh-timeline/releases/tag/v0.8.0)

{{< ghcard "https://github.com/ToshihitoKon/gh-timeline" >}}

自分が関わっているGitHubのPull RequestとIssueの動きを、ターミナルにタイムラインとして流し続けるTUIツールを作りました。`gh`の拡張として動きます。

## なにができるのか

起動しておくと5分おきにGitHubを見に行って、新しい動きがあればブロックとして上に積んでいきます。

```text
gh-timeline — @you                       checked 14:05 · next 14:10 · every 5m0s
 timeline │ open PRs (54)
▐ --- 14:05 ---
▐ ● owner/repo IS#45 Something broken
▐ │   14:03 closed carol
▐ ● owner/repo PR#130 Fix typo
▐ │   14:01 review requested dave → you, erin

  --- 14:00 ---
  ● owner/repo PR#123 Add feature
  │   13:59 commented (2) bob
  │   13:58 approved alice
↑/↓: scroll  g/G: top/bottom  space: mark read  tab: switch  r: refresh  q: quit
```

対象になるのは次のどれかに当てはまるPR / Issueです。

- 自分が作った
- 自分にアサインされている
- 自分にレビュー依頼が来ている（`-team-reviews`を付けるとチーム宛ても）
- 自分がレビューした

拾うイベントはコメント、Approve / Changes requested、レビューコメントへの返信、push / force-push、マージ・クローズ・リオープン、レビュー依頼、アサイン、Draft⇔Ready、他のPR / Issueからの参照あたり。だいたい「通知が来て見に行くやつ」はカバーしているつもりです。

### 見た目のこだわり

- 左端の`▐`が未読マーク。`Space`で全部既読にできる
- 同じ人が連続でコメントしたら`commented (3)`のようにまとめる
- 自分の操作は暗く表示する。自分のpushで自分のPRが光っても嬉しくないので
- botの操作には🤖を付ける。renovateやdependabotのコメントを人間と見分けたい
- PR番号の色で状態がわかる（open / draft / merged / closed）
- リポジトリと番号はOSC 8のハイパーリンクになっていて、ターミナルからクリックでブラウザで開ける

### 自分のOpen PR一覧

`Tab`で、関わっているOpenなPRの一覧に切り替えられます。v0.7.0で追加しました。

```text
54 open pull requests · as of 14:05
        14:03  yours      owner/repo PR#130 Fix typo
  12/04 17:35  requested  owner/repo PR#98 New parser
        11/16  reviewed   owner/repo PR#77 Add index
   2024/12/07  assigned   owner/other PR#3 Draft idea
```

タイムラインは「いま何が起きたか」、こっちは「いま何を抱えているか」を見る用途です。v0.8.0では、チーム宛てのレビュー依頼で誰もまだレビューしていないものを強調するようにしました。誰かが拾ってくれるだろう、で放置されがちなやつです。

## インストールと使い方

[GitHub CLI](https://cli.github.com/)で`gh auth login`済みであれば、拡張として入れるだけです。認証は`gh`と同じものを使います。

```bash
$ gh extension install ToshihitoKon/gh-timeline
$ gh timeline
```

起動時は直近30分を表示し、その後5分おきに更新を確認します。

```bash
# 起動時に24時間さかのぼり、2分おきに確認する
$ gh timeline -since 24h -interval 2m

# チーム宛てのレビュー依頼も含める
$ gh timeline -team-reviews

# TUIを立ち上げず、一回だけ取得して標準出力に出す
$ gh timeline -dump
```

`-dump`はTUIと同じ内容をプレーンテキストで出すので、朝イチに`gh timeline -dump -since 24h`で昨日からの動きをざっと見る、みたいな使い方もできます。

`go install github.com/ToshihitoKon/gh-timeline/cmd/gh-timeline@latest`で単体コマンドとして入れることもできます。

## 中身の話

Goで、TUIは[Bubble Tea](https://github.com/charmbracelet/bubbletea)と[Lip Gloss](https://github.com/charmbracelet/lipgloss)、GitHub APIは[go-gh](https://github.com/cli/go-gh)経由で叩いています。

### GraphQLのsearchでまとめて取る

上の4条件（`author:@me` / `assignee:@me` / `user-review-requested:@me` / `reviewed-by:@me`）をGraphQLの`search`で一度に投げて、各PR / Issueの`timelineItems`と`reviews`を直近10件ずつ取ってきます。前回のポーリング以降に`updatedAt`が進んだものだけ見て、イベントIDで既に表示したかどうかを判定しています。

作っていてハマったのは、GitHubのタイムラインが思ったよりも素直じゃないところでした。

- **既存スレッドへの返信で作られたレビューは`timelineItems`に入らない。** `updatedAt`だけ進んで何も拾えない、という状態になるので、レビューは`reviews`から別に取っている
- **`Closes #34`でIssueを参照すると、Issue側には`CrossReferencedEvent`しか残らない。** これを取らないと「何か更新されたけど何かわからない」になる
- **コミットの時刻は`committedDate`で、pushされた時刻ではない。** 昨日書いて今日pushしたコミットが、昨日のところに表示されてしまう。そこでブランチのpush履歴（REST）を引いて、push時刻で表示するようにした
- **マージの1秒後に`ClosedEvent`が記録される。** マージしたPRに`merged`と`closed`が両方出てしまうので、片方を落としている
- **GraphQLの`Bot`の`login`には`[bot]`が付かない。** RESTと違うので、`__typename`を見てbotかどうか判定している

GraphQLのクエリコストもそれなりに気にしていて、取る件数はコストと「1回のポーリング間隔に起きる操作はだいたいこのくらい」のバランスで決めています。

### リリースまわり

PRはsquash mergeで、タイトルをConventional Commitsで書いておけばrelease-pleaseがCHANGES.mdとリリースPRを作り、マージするとGoReleaserがバイナリを上げてReleaseを公開する、という流れにしています。`gh extension upgrade`はdraftのReleaseを拾わないので、バイナリが揃う前のReleaseを掴まれることがないようにしてあります。

## 制限

- 1回のポーリングで各条件100件まで
- PR / Issueごとのイベントは直近10件まで。間隔中にそれ以上動いたら古いものは出ない
- タイムラインはメモリ上にしか持っていないので、再起動すると`-since`からやり直し
- 色はダークテーマ前提

---

GitHubの通知やメールで追うよりも、ターミナルの片隅に流しておいて「何か動いたな」と気付けるのが気に入っています。tmuxで使う場合のマウスホイールやリンクの設定はREADMEのTipsに書いてあるので、そちらも参照してください。
