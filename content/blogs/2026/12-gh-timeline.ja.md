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

### 自分のOpen PR一覧

`Tab`で、関わっているOpenなPRの一覧に切り替えられます。v0.7.0で追加しました。

```text
54 open pull requests · as of 14:05
        14:03  yours      owner/repo PR#130 Fix typo
  12/04 17:35  requested  owner/repo PR#98 New parser
        11/16  reviewed   owner/repo PR#77 Add index
   2024/12/07  assigned   owner/other PR#3 Draft idea
```

タイムラインは「いま何が起きたか」、こっちは「いま何を抱えているか」を見る用途です。v0.8.0からは、チーム宛てのレビュー依頼のうち、作成者以外がまだ誰もレビューしていないものを強調表示します。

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

## GraphQL APIのコスト

ポーリングし続けるツールなので、GitHub APIのレート制限をどれだけ使うかは気にしておく必要があります。GraphQL APIの上限は1ユーザーあたり1時間5,000ポイントで、`gh`や他のツールと同じトークンを使っていればその枠を共有します。使い切ると、gh-timelineだけでなく同じトークンを使う他の`gh`コマンドも止まります。

gh-timelineの1回のポーリングのコストは次のとおりです。

- **通常は13ポイント**: タイムライン用の検索が12ポイント、Open PR一覧が1ポイント
- **最大49ポイント**: 4つの検索条件すべてで結果が多く、それぞれ上限の100件までページングした場合

検索結果は1ページ25件ずつ取っています。GraphQLのコストは取得件数にほぼ比例する一方、2回目以降のポーリングは前回からの十数分ぶんしか検索しないので、ヒットするのは普通数件です。そのため1ページを小さくして、通常時のコストを下げています。

1時間あたりに直すとこうなります。

| 間隔 | 通常（13pt/回） | 最大（49pt/回） |
|---|---|---|
| 5分（デフォルト） | 156pt | 588pt |
| 2分 | 390pt | 1,470pt |
| 1分（最小） | 780pt | 2,940pt |

`-interval`の最小値が1分なのはこのためです。30秒にすると最悪のケースで1時間5,880ポイントになり、上限を超えてしまいます（v0.4.1までは30秒まで指定できましたが、この理由でv0.5.0から1分に引き上げました）。

その他の注意点です。

- `-dump`はOpen PR一覧を取らないので、通常12ポイント、最大48ポイントです
- `-since`を長くして起動すると、初回はヒット数が増えてページングが発生しやすくなります
- pushの時刻を調べるため、新しいコミットがあったPRについてはREST APIでブランチのpush履歴を取ります。こちらはGraphQLとは別枠（RESTの1時間5,000リクエスト）で、コミットが増えていないブランチは前回の結果を使い回します。同時に投げるのは4件までにして、セカンダリレート制限にかからないようにしています

## 制限

- 1回のポーリングで各条件100件まで
- PR / Issueごとのイベントは直近10件まで。間隔中にそれ以上動いたら古いものは出ない
- タイムラインはメモリ上にしか持っていないので、再起動すると`-since`からやり直し
- 色はダークテーマ前提

---

tmuxで使う場合のマウスホイールやリンクの設定はREADMEのTipsに書いてあるので、そちらも参照してください。
