# Lab 01 · Advanced Git: Summary

- **Name:** Manjappa Gowda
- **ID:** 261100670024
- **Repository:** https://github.com/ManjappaGowda/cce5051-lab01--261100670024-
- **Final lab implementation commit before summary completion:** 667542c
- **Git version:** 2.53.0

---

## Exercise 1 · Anatomy of a Conflict

**Conflicted `team.md` (with diff3 markers):**

```text
Ours (main):
Lead: Ravi
Base (common ancestor):
Lead: TBD
Theirs (incoming branch):
Lead: Asha
```

**What base / ours / theirs represented here:**

- Base: `Lead: TBD` – the original common version before the branches were modified.
- Ours: `Lead: Ravi` – the changes in the current `main` branch.
- Theirs: `Lead: Asha` – the changes in the incoming `feature/lead` branch.

A merge conflict occurred because both branches modified the same line differently. Git could not automatically decide which change should be retained.

**What `git merge --abort` restored and why it was safe:**

The command `git merge --abort` cancelled the ongoing merge and restored the working tree and index to their pre-merge state. It was safe because the original changes were committed before starting the merge.

**Final conflict resolution:**

```text
# Team

Lead: Asha (co-lead: Ravi)
Repo: cce5051
```

The final merge commit in the sandbox was `f070884` (`Resolve handmade team conflict`).

---

## Exercise 2 · Multi-file Conflicts

**The `inventory.py` conflict as Git showed it:**

```python
Ours (main):
def total_value(items, discount_pct=0):
    """Return the total value of (price, qty) items after a percentage discount."""
    subtotal = sum(line_total(p, q) for p, q in items)
    return round(subtotal * (100 - discount_pct) / 100, 2)
Base (common ancestor):
def total_value(items):
    """Return the total value of (price, qty) items."""
    return sum(line_total(p, q) for p, q in items)
Theirs (incoming branch):
def total_value(items, tax_pct=0):
    """Return the total value of (price, qty) items including sales tax."""
    subtotal = sum(line_total(p, q) for p, q in items)
    return round(subtotal * (100 + tax_pct) / 100, 2)
```

**My final `total_value`:**

```python
def total_value(items, discount_pct=0, tax_pct=0):
    """Return total value after discount and sales tax."""
    subtotal = sum(line_total(p, q) for p, q in items)
    discounted = subtotal * (100 - discount_pct) / 100
    total = discounted * (100 + tax_pct) / 100
    return round(total, 2)
```

**Why side-picking would have been wrong for `config.ini`:**

Choosing only ours would lose the tax branch's low-stock threshold of 3. Choosing only theirs would lose the main branch's INR currency setting. Therefore, both changes had to be preserved:

```ini
[store]
name = Corner Books
currency = INR
low_stock_threshold = 3
```

**Other files resolved:**

- `README.md`: Preserved both Discounts and Tax documentation.
- `test_inventory.py`: Preserved the basic, discount and tax tests and added `test_discount_then_tax`.

**Calculation:**

Total = Price × Quantity × (1 − Discount/100) × (1 + Tax/100)

Example:

100 × 0.90 × 1.18 = 106.20

**Verification:**

- Removed all conflict markers from the four files.
- Ran `git diff --check`.
- Resolved and committed the merge as `b7928a1` (`Resolve multi-file conflicts`).
- The exact standalone Python test output was not retained. The official checker confirmed that `test_inventory.py` passes.
- Official checker: `./scripts/check.sh ex02` — 8 passed, 0 failed.

**`git lg` after the merge:**

```text
*   b7928a1 (HEAD -> main) Resolve multi-file conflicts
|\
| * a1b1c94 (feature/tax) Add sales tax support
* | 7991d1f Add percentage discount support
|/
* 4920ff2 Initial inventory module
```

---

## Exercise 3 · Rebase with Repeated Conflicts

**Where the rebase stopped, and why commit B didn't:**

The rebase stopped when Git replayed the first commit that modified the report header because the same area had also been changed on the target branch. Git paused so I could resolve the conflict before continuing. Commit B had not yet been replayed at the first stop. After resolving the header conflict and continuing, Git encountered the later footer conflict.

**What ours / theirs meant at stop 1:**

During a rebase, ours refers to the new base being built (the target branch and any commits already replayed). Theirs refers to the commit currently being replayed from the feature branch. This differs from how ours and theirs are often interpreted during an ordinary merge.

**`git range-diff main ORIG_HEAD HEAD`:**

The exact terminal output was not retained. The final branch history and official checker verified the rebase result.

**Meaning of the `=` and `!` lines:**

In `git range-diff`, `=` indicates that a commit's patch is equivalent before and after the rewrite. `!` indicates that the corresponding commit's patch changed during the rewrite. The command helps compare the old and new commit series.

**Final report implementation:**

```python
"""Builds a plain-text monthly report."""


def header(period):
    return f"Monthly Sales Report - {period}"


def body(rows):
    return "\n".join(f"- {row}" for row in rows)


def footer(pages=1):
    return f"Generated by reportgen v2 - {pages} page(s)"
```

The official checker confirmed 7 passed, 0 failed.

---

## Exercise 4 · Reset vs revert

| Mode | What it did in this exercise |
|---|---|
| `--soft` | Moved HEAD back while keeping the changes staged. I used it to combine the configuration commits before creating one replacement commit. |
| `--mixed` | Moved HEAD back and reset the index, but kept the working-tree changes. I used it to remove the debug commit while retaining its file changes before deleting the unwanted file. |
| `--hard` | Moves HEAD, the index, and working tree to the target commit. Changes in the working tree can be discarded. |

**Why the bug fix had to be a revert:**

The bug commit had already been pushed and was part of shared history. Rewriting published history with reset and force-push could disrupt other collaborators. `git revert` created a new commit that reversed the bug commit's changes while preserving the existing history.

**Final `git lg`:**

```text
4e965bc Revert "Introduce shouting bug"
a35a3c3 Add config loader
39ac264 (origin/main) Add docs
a160696 Introduce shouting bug
875544b Add farewell module
3fa09cd Add greeting module
```

The official checker confirmed 7 passed, 0 failed.

---

## Exercise 5 · Disaster recovery with reflog

**The reflog I used (relevant commit references):**

```text
a0c2e25 Add export tests
253625e Experiment: benchmark notes
```

The exact original reflog display, including its HEAD@ positions, was not retained.

**Recovery commands:**

```bash
git reset --hard a0c2e25
git branch experiment 253625e
```

**Why the deleted branch was still recoverable:**

Deleting a branch removes its reference, not necessarily the commits themselves. The commits were still reachable through the reflog and their commit objects had not yet been garbage-collected. I recovered the commit IDs and recreated the branch reference.

**One loss the reflog cannot recover:**

Uncommitted changes that were never recorded in a commit or otherwise saved may not be recoverable through the reflog. The reflog records changes to Git references, not every edit made to files.

The official checker confirmed 6 passed, 0 failed.

---

## Exercise 6 · Interactive rebase

**Part A: the todo list I used:**

I used interactive rebase to organize the search branch into three clean commits and correct the commit subjects. The final order was:

```text
pick 5d3fd60 Add search index
pick f2b45b9 Add query parser
pick cf1c8d9 Add search tests
```

The commit subjects were corrected using the reword operation during the interactive rebase.

**Before / after `git log --oneline main..` and the tree IDs:**

The final search branch contained these three commits:

```text
cf1c8d9 Add search tests
f2b45b9 Add query parser
5d3fd60 Add search index
```

The checker confirmed that the final tree was identical to the original messy branch, so no file content was lost. The exact before/after tree ID values were not retained.

**Why equal tree IDs matter:**

A Git tree ID identifies the contents and structure of a snapshot. Equal tree IDs mean both commits represent the same file contents and directory structure, even if their commit IDs differ because the history or commit metadata changed.

**Part B: reflog line and command used:**

I recovered the export branch using its previous reflog entry:

```bash
git reset --hard 'feature/export@{1}'
```

This restored the branch to the previous four-commit version, including `json_exporter.py`.

**When I'd use `squash` instead of `fixup`:**

I use `squash` when I want to combine commits and edit their combined commit message. I use `fixup` when the later commit is only a correction to an earlier commit and I want to keep the earlier commit message without combining messages.

The official checker confirmed 8 passed, 0 failed.

---

## Exercise 7 · `rebase --onto` & `--force-with-lease`

**`git lg` before and after `--onto`:**

Before:

```text
main:                  804e1fa Add logging
feature/payments:      aa122cc Add payment model
                       c91e6fb Add payment API
```

The payments branch also contained two unwanted Legacy UI commits:

```text
06d899b
d31cf8f
```

I removed those commits from the feature branch using:

```bash
git rebase --onto main d31cf8f feature/payments
```

Afterward, the payments branch contained the payment model and API on top of main. The colleague's validation commit was subsequently integrated, giving the final order: model, API, validation.

**The `--force-with-lease` rejection message:**

The exact terminal rejection text was not retained. The push was rejected because a colleague had updated the remote branch after my last fetch, making my local remote-tracking information stale. The checker confirmed that the lease rejection really happened.

**What `--force` would have destroyed:**

A normal force push could have overwritten the colleague's newly pushed validation commit (`f87c1b8 Add payment validation`) on the remote branch. `--force-with-lease` protected that update by refusing to overwrite an unexpected remote tip.

The official checker confirmed 6 passed, 0 failed.

---

## Exercise 8 · Merge vs rebase strategies

**Graph of try-noff / try-squash / try-ff:**

```text
                         feature/notifications
                         (3 feature commits)
                         /       |       \
main -------------------+--------+--------+
                        |        |        |
try-ff:       main -- commit -- commit -- commit

try-noff:     main -------------------- merge commit
                                      /
                              feature commits

try-squash:   main -- one squash commit
```

All three resulting branches had the same final file tree. The main branch itself was left unchanged.

| Strategy | History shape | Keeps individual commits? | Easy to revert a whole feature? |
|---|---|---|---|
| Merge commit (`--no-ff`) | Preserves a merge commit and both branch histories | Yes | Yes, by reverting the merge commit with the correct mainline parent |
| Rebase + fast-forward | Linear history; feature commits are replayed on the target branch | Yes | Possible, but the feature is not represented by one merge commit |
| Squash | One ordinary commit containing the combined feature changes | No; combines them into one commit | Yes, by reverting the squash commit |

The official checker confirmed 6 passed, 0 failed.

---

## Exercise 9 · Capstone: worktrees & parallel agents

**`git worktree list` with all four worktrees, and the "already used by worktree" error:**

The exact original `git worktree list` output and error text were not retained. During the exercise, I used separate worktrees for the main repository and the auth, search, and billing agent branches. Git prevents checking out the same branch in multiple worktrees at the same time, which caused the already-used-by-worktree error. I removed the extra worktrees and pruned them after integration.

**Strategy I chose to integrate the agents' work, and why:**

I integrated the auth, search, and billing work into main in a controlled sequence. I used a fast-forward merge for auth and merge commits for search and billing. This preserved the feature integration points and allowed the work to be reviewed separately. I also resolved the CHANGELOG conflict while preserving all three feature entries.

**Billing's wrong base: what goes wrong and how I fixed it:**

The billing branch was based on an earlier commit instead of the updated main branch. Merging it directly could duplicate earlier commits or produce an incorrect history. I corrected its base using:

```bash
git rebase --onto main af1164b agent/billing
```

I resolved the CHANGELOG conflict and then integrated billing into main.

**Final `git lg` of main:**

```text
136e556 Merge billing module
7426e24 Add billing selftest
bf76db4 Add invoice model
976c456 Merge search module
685642c Document search changes
aa89d52 Add search module
7676e4e Fix auth configuration
60e0649 Document auth changes
cb65c55 Add auth module
fa90d95 Add session TTL setting
af1164b Raise default timeout to 30s
039ca14 Initial agents-hub
```

The official checker confirmed 11 passed, 0 failed.

---

## Evidence tasks

- **E1 merge commit (hash):** `f694da2` — Resolve evidence E1 merge conflict.
- **E2 pull request URL and merge button used:** The branch creation link was `https://github.com/ManjappaGowda/cce5051-lab01--261100670024-/pull/new/evidence/merge-strategy`. I merged the pull request using GitHub's **Squash and merge** option. The exact numbered pull request URL was not retained.

**`./scripts/check.sh all` and `./scripts/check.sh evidence`:**

```text
./scripts/check.sh all
Result: 62 passed, 0 failed (git 2.53.0)

./scripts/check.sh evidence
Result: 5 passed, 0 failed (git 2.53.0)
```

---

## Discussion questions

**D1. Merge vs rebase.** A team of 6 developers ships a service several times a week. Which integration strategy would you recommend for feature branches, and why? What does the team give up with your choice?

For a team of six developers shipping several times a week, I would recommend rebasing short-lived feature branches onto the latest main branch and then using fast-forward integration when a linear history is preferred. This keeps the history easy to read and avoids unnecessary merge commits. The trade-off is that rebasing rewrites commit IDs and does not preserve the original branch integration points. For shared branches, merge commits are safer because they preserve the collaboration history.

**D2. The golden rule.** State the golden rule of rebasing in your own words. Describe one situation where breaking it is acceptable, and what the team must do to make it safe.

The golden rule is not to rebase commits that other people may already have based their work on. Rebasing changes commit IDs and can make shared history difficult to reconcile. Breaking this rule can be acceptable when the team explicitly coordinates a history rewrite. Everyone affected must stop pushing, communicate the rewrite, fetch the updated history, and rebase or reset their local branches carefully.

**D3. `--force-with-lease`.** Explain exactly what the lease checks, and describe a situation where even `--force-with-lease` can overwrite a colleague's work.

`--force-with-lease` checks that the remote branch is still at the commit I expect before allowing a force update. If another person has pushed a new commit since my last fetch, the lease normally rejects my push. However, if I fetch the colleague's update and then intentionally or accidentally rewrite my local branch without incorporating it, a subsequent lease can accept the push because my expected remote tip is now updated. The colleague's commit could then be overwritten.

**D4. Worktrees and AI agents.** You are running three AI coding agents in parallel on one repository. Why are worktrees a better fit than three clones? What new risk do they introduce, and how would you manage it?

Worktrees allow three agents to work in separate directories while sharing one Git repository and its object database. Compared with three clones, they reduce duplicated repository data and make it easier to manage branches and integrate work. The risk is that agents may interfere through shared repository metadata, branch references, or concurrent operations. I would assign each agent a separate branch and worktree, avoid checking out the same branch twice, coordinate Git operations, review changes before merging, and remove unused worktrees afterward.

**D5. Recovery.** A teammate says "I ran `git reset --hard` and lost a day's work". What questions do you ask first, and what will you try, in order?

First, I would ask which repository and branch were affected, which exact command was run, whether the work had been committed or staged, and whether the terminal is still open. I would avoid running more cleanup commands. Next, I would inspect `git status`, `git log`, and `git reflog` to identify the previous HEAD and any recoverable commits. If the missing work was committed, I would create a branch at the recovered commit or reset to it. If it was staged, I would inspect Git's available objects and index state. If the changes were never committed or staged, I would check editor local history, IDE recovery, backups, and filesystem snapshots. The reflog can recover previous references, but it cannot guarantee recovery of uncommitted file edits.

---

## Declaration

- **AI assistance used:** yes
- **If yes, which tool and for what:** ChatGPT – explanations of Git concepts, practical command guidance and assistance in preparing the lab summary.

I confirm that the command outputs included in this report are from my terminal. Where exact historical terminal output was not retained, I have stated that rather than inventing it.
