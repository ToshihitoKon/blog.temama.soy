---
title: I built gh-timeline, a terminal timeline of the PRs and issues I'm involved in
date: 2026-12-14
slug: gh-timeline
kind: page
draft: false
---

Version at the time of writing: [v0.8.0](https://github.com/ToshihitoKon/gh-timeline/releases/tag/v0.8.0)

{{< ghcard "https://github.com/ToshihitoKon/gh-timeline" >}}

I built a TUI that keeps streaming activity on the GitHub pull requests and issues I'm involved in, as a timeline in the terminal. It runs as a `gh` extension.

## What it does

Leave it running and it checks GitHub every 5 minutes, stacking new activity as blocks at the top.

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

It follows pull requests and issues that:

- you opened
- are assigned to you
- request your review (add `-team-reviews` to include your teams)
- you have reviewed

The events it picks up are comments, approvals / changes requested, replies to review comments, pushes and force-pushes, merges, closes and reopens, review requests, assignments, draft ⇔ ready, and references from other PRs and issues. That should cover most of the things you would get a notification for.

### Your open pull requests

`Tab` switches to a list of the open pull requests you are involved in. This came in v0.7.0.

```text
54 open pull requests · as of 14:05
        14:03  yours      owner/repo PR#130 Fix typo
  12/04 17:35  requested  owner/repo PR#98 New parser
        11/16  reviewed   owner/repo PR#77 Add index
   2024/12/07  assigned   owner/other PR#3 Draft idea
```

The timeline answers "what just happened"; this list answers "what am I holding right now". Since v0.8.0, it highlights team review requests that nobody other than the author has reviewed yet.

## Install and usage

If you have the [GitHub CLI](https://cli.github.com/) and have run `gh auth login`, install it as an extension. It uses the same credentials as `gh`.

```bash
$ gh extension install ToshihitoKon/gh-timeline
$ gh timeline
```

On startup it shows the last 30 minutes, then checks for updates every 5 minutes.

```bash
# Look back 24 hours on startup and check every 2 minutes
$ gh timeline -since 24h -interval 2m

# Include review requests sent to your teams
$ gh timeline -team-reviews

# Fetch once and print to stdout without starting the TUI
$ gh timeline -dump
```

`-dump` prints the same content as plain text, so something like `gh timeline -dump -since 24h` first thing in the morning gives a quick look at what happened since yesterday.

You can also install it as a standalone command with `go install github.com/ToshihitoKon/gh-timeline/cmd/gh-timeline@latest`.

## GraphQL API cost

Since it keeps polling, it matters how much of GitHub's API rate limit it uses. The GraphQL API allows 5,000 points per user per hour, and if you use the same token as `gh` and other tools, they share that budget. Once it runs out, not only gh-timeline but also other `gh` commands using the same token stop working.

One gh-timeline poll costs:

- **13 points usually**: 12 for the timeline searches and 1 for the open pull request list
- **49 points at most**: when all four search conditions have many hits and each pages up to its limit of 100 results

Search results are fetched 25 per page. GraphQL cost is roughly proportional to the number of items requested, while from the second poll on the search covers only the ten-odd minutes since the previous one, so there are usually just a few hits. A small page keeps the usual cost down.

Per hour, that is:

| Interval | Usual (13 pt/poll) | Worst (49 pt/poll) |
|---|---|---|
| 5 min (default) | 156 pt | 588 pt |
| 2 min | 390 pt | 1,470 pt |
| 1 min (minimum) | 780 pt | 2,940 pt |

This is why the minimum `-interval` is 1 minute. At 30 seconds, the worst case would be 5,880 points per hour, over the limit (up to v0.4.1, 30 seconds was accepted; v0.5.0 raised the minimum to 1 minute for this reason).

A few more notes:

- `-dump` does not fetch the open pull request list, so it costs 12 points usually and 48 at most
- Starting with a long `-since` makes the first poll more likely to hit many results and page
- To find when commits were pushed, it fetches the branch's push history with the REST API for pull requests with new commits. That counts against the separate REST limit (5,000 requests per hour), and branches without new commits reuse the previous result. At most 4 of these requests run at once, to stay clear of the secondary rate limit

## Limitations

- Up to 100 results per condition per poll
- Up to the 10 most recent events per PR / issue per poll. If more happened in one interval, the older ones are not shown
- The timeline lives in memory only; after a restart it starts again from `-since`
- Colors are tuned for dark terminals

---

If you use it in tmux, the README's Tips section covers setting up the mouse wheel and links.
