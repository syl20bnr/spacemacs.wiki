This guide is for collaborators. It describes the Pull Requests merging
procedure using [Magit][], [magit-gh-pulls][] and [Waffle.io][].

## Overview
We don't use the GitHub green button to merge, squash or rebase a PR. Instead we
work with PR offline, editing history and fixing things in new commits. When
everything is OK we push to the develop branch all the commits at once.

This strategy allow us to concentrate on the PR content instead of the form,
i.e. a PR does not need to be perfect to be merged since we can fix the form
offline and push all the commits at once.

In this document we'll see how to work offline with PR using [Magit][] and its
extension [magit-gh-pulls][].

This approach has a big downside though: several collaborators could work on the
same PR at the same time. To fix this we use [Waffle.io][] to flag PRs that are
being merged.

## Working with PRs using magit-gh-pulls
[magit-gh-pulls][] comes with the GitHub layer. Once installed press `#g` in
Magit status buffer to fetch all the PRs.

On a given PR use `#f` to fetch its commits and expand the PR with `TAB`.
Cherry-pick all the commits at once by selecting them all and press `AA RET`. In
case of conflicts, first resolve them by editing the files and staging them,
then continue the cherry-picking operation with `AA`. If there is any issue
abort with `Aa`.

It is also possible to pull the PR commits into a new branch but I rarely use
that and cherry-pick directly into develop branch, I then revert to older commit
if needed.

*Tip:* magit-gh-pulls can be pretty slow since we have a lot of pending PRs. I
often open two Emacs so I can work wit a Magit status without all the PRs
loaded.

## Using Waffle.io to better collaborate
[Waffle.io][] is a great project management service based on GitHub issue tags.
We can use this service to mark the PRs we are currently working on so we don't
duplicate our effort.

### Step by step guide

Go to [Waffle.io Spacemacs project page][waffle-project] and log in with your
GitHub account. You'll see the Kanban board like this:

![waffle_kanban](img/waffle_kanban.png)

First be sure to change the filter to `PRs only`.

![waffle_pr_filter](img/waffle_pr_filter.png)

The important columns are `Merging...` and `Merged`. Each column is bound to
a tag. Moving a card from one column to another updates the tags of the
corresponding issue. Cards in `Merging...` column get the `merging...` tag and
cards in `Merged` column get the `merged` tag.

When you are working on a PR in Magit move the corresponding card to the
`Merging...` column and assign the card to you.

![waffle_merging](img/waffle_merging.png)

When you have finished cherry-picking the PR then move the card to the `Merged`
column. You are not compelled to push the cherry-picked PR directly after moving
the card to the `Merged` column, you can push them later, the important thing is
to correctly move the cards to the `Merged` column to show other collaborators
that this PR is merged (it shows also the tag `merged` for contributors and
users).

![waffle_merged](img/waffle_merged.png)

Finally when you push all the cherry-picked PRs to the develop branch you can
use the `Merged` column to quickly navigate to the issue using the little GitHub
button on the card and close it with an explanation of what you did (optional)
and the now familiar sentence:

```
Thank you !
Cherry-picked into develop branch, you can safely delete your branch.
```

*Tip:* You can use the `save reply` feature of GitHub to save this sentence.

![github_saved_reply](img/github_saved_reply.png)

[Magit]: https://magit.vc/
[magit-gh-pulls]: https://github.com/sigma/magit-gh-pulls
[Waffle.io]: https://waffle.io
[waffle-project]: https://waffle.io/syl20bnr/spacemacs
