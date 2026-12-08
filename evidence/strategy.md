# Evidence E2: Merge Strategy

## Preferred strategy

I prefer rebase and fast-forward merges for short-lived feature branches when a linear history is useful.

For shared feature branches, I prefer merge commits because they preserve the branch history and make integration points visible.

## Comparison

- Fast-forward: moves the target branch pointer forward when histories are linear.
- Merge commit: combines histories and preserves the merge point.
- Squash merge: combines all feature commits into one commit on the target branch.
- Rebase: replays commits on top of another base to create a linear history.

## Choice

For this exercise, I will use a squash merge through a GitHub pull request.
