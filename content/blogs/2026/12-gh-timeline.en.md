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

### Details I cared about

- The `▐` at the left edge marks unread blocks. `Space` marks everything as read
- Consecutive comments by the same person are combined, as in `commented (3)`
- Your own actions are dimmed. Your own push lighting up your own PR is not news
- Bot actions get 🤖, so comments from renovate or dependabot stand apart from humans
- The color of the number tells the state (open / draft / merged / closed)
- The repository and number are OSC 8 hyperlinks, so you can click them in the terminal to open the page in a browser

### Your open pull requests

`Tab` switches to a list of the open pull requests you are involved in. This came in v0.7.0.

```text
54 open pull requests · as of 14:05
        14:03  yours      owner/repo PR#130 Fix typo
  12/04 17:35  requested  owner/repo PR#98 New parser
        11/16  reviewed   owner/repo PR#77 Add index
   2024/12/07  assigned   owner/other PR#3 Draft idea
```

The timeline answers "what just happened"; this list answers "what am I holding right now". In v0.8.0 it also highlights team review requests that nobody has reviewed yet — the kind that sit around because everyone assumes someone else will pick them up.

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

## Under the hood

It is written in Go, with [Bubble Tea](https://github.com/charmbracelet/bubbletea) and [Lip Gloss](https://github.com/charmbracelet/lipgloss) for the TUI, and calls the GitHub API through [go-gh](https://github.com/cli/go-gh).

### One GraphQL search for everything

The four conditions above (`author:@me` / `assignee:@me` / `user-review-requested:@me` / `reviewed-by:@me`) go out in one GraphQL `search`, which also fetches the latest 10 `timelineItems` and `reviews` for each PR and issue. It looks only at items whose `updatedAt` moved since the last poll, and tells events already shown by their IDs.

What tripped me up was that GitHub's timeline is less straightforward than I expected:

- **Reviews created by replying to an existing thread are not in `timelineItems`.** Only `updatedAt` moves and there is nothing to show, so reviews are fetched separately from `reviews`
- **Referencing an issue with `Closes #34` leaves only a `CrossReferencedEvent` on the issue.** Without it, you get "something changed, but who knows what"
- **A commit's time is its `committedDate`, not when it was pushed.** A commit written yesterday and pushed today shows up under yesterday. So it fetches the branch's push history (REST) and shows commits at their push time
- **A `ClosedEvent` is recorded a second after a merge.** Merged PRs would show both `merged` and `closed`, so one is dropped
- **In GraphQL, a `Bot`'s `login` has no `[bot]` suffix.** Unlike REST, so it checks `__typename` to tell bots apart

I also kept an eye on GraphQL query cost; the number of items fetched is a balance between cost and roughly how much happens within one polling interval.

### Releases

PRs are squash-merged with Conventional Commits titles. release-please writes CHANGES.md and the release PR, and merging it lets GoReleaser upload the binaries and then publish the Release. `gh extension upgrade` ignores draft Releases, so nobody picks up a Release before its binaries are there.

## Limitations

- Up to 100 results per condition per poll
- Up to the 10 most recent events per PR / issue per poll. If more happened in one interval, the older ones are not shown
- The timeline lives in memory only; after a restart it starts again from `-since`
- Colors are tuned for dark terminals

---

Rather than chasing GitHub notifications or email, I like keeping this in a corner of the terminal and noticing when something moved. If you use it in tmux, the README's Tips section covers setting up the mouse wheel and links.
