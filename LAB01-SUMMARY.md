# Lab 01 · Advanced Git: Summary

- **Name:** Manjappa Gowda
- **ID:** 261100670024
- **Repository:** https://github.com/ManjappaGowda/cce5051-lab01--261100670024-
- **Final commit:** TODO
- **Git version:** TODO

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
- Python test output: TODO – insert actual terminal output.
- Official checker output: TODO – insert actual terminal output.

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

**Where the rebase stopped, and why commit B didn't:** TODO

**What ours / theirs meant at stop 1:** TODO

**`git range-diff main ORIG_HEAD HEAD`:**

```text
TODO
```

**Meaning of the `=` and `!` lines:** TODO

---

## Exercise 4 · Reset vs revert

| Mode | What it did in this exercise |
|---|---|
| `--soft` | TODO |
| `--mixed` | TODO |
| `--hard` | TODO |

**Why the bug fix had to be a revert:** TODO

**Final `git lg`:**

```text
TODO
```

---

## Exercise 5 · Disaster recovery with reflog

**The reflog I used (lines I relied on marked with `<==`):**

```text
TODO
```

**Recovery commands:**

```bash
TODO
```

**Why the deleted branch was still recoverable:** TODO

**One loss the reflog cannot recover:** TODO

---

## Exercise 6 · Interactive rebase

**Part A: the todo list I used:**

```text
TODO
```

**Before / after `git log --oneline main..` and the tree IDs:**

```text
TODO
```

**Why equal tree IDs matter:** TODO

**Part B: reflog line and command used:** TODO

**When I'd use `squash` instead of `fixup`:** TODO

---

## Exercise 7 · `rebase --onto` & `--force-with-lease`

**`git lg` before and after `--onto`:**

```text
TODO
```

**The `--force-with-lease` rejection message:**

```text
TODO
```

**What `--force` would have destroyed:** TODO

---

## Exercise 8 · Merge vs rebase strategies

**Graph of try-noff / try-squash / try-ff:**

```text
TODO
```

| Strategy | History shape | Keeps individual commits? | Easy to revert a whole feature? |
|---|---|---|---|
| Merge commit (`--no-ff`) | TODO | TODO | TODO |
| Rebase + fast-forward | TODO | TODO | TODO |
| Squash | TODO | TODO | TODO |

---

## Exercise 9 · Capstone: worktrees & parallel agents

**`git worktree list` with all four worktrees, and the "already used by worktree" error:**

```text
TODO
```

**Strategy I chose to integrate the agents' work, and why:** TODO

**Billing's wrong base: what goes wrong and how I fixed it:** TODO

**Final `git lg` of main:**

```text
TODO
```

---

## Evidence tasks

- **E1 merge commit (hash):** TODO
- **E2 pull request URL and merge button used:** TODO

**`./scripts/check.sh all` and `./scripts/check.sh evidence`:**

```text
TODO
```

---

## Discussion questions

**D1. Merge vs rebase.** A team of 6 developers ships a service several times a week. Which integration strategy would you recommend for feature branches, and why? What does the team give up with your choice?

TODO

**D2. The golden rule.** State the golden rule of rebasing in your own words. Describe one situation where breaking it is acceptable, and what the team must do to make it safe.

TODO

**D3. `--force-with-lease`.** Explain exactly what the lease checks, and describe a situation where even `--force-with-lease` can overwrite a colleague's work.

TODO

**D4. Worktrees and AI agents.** You are running three AI coding agents in parallel on one repository. Why are worktrees a better fit than three clones? What new risk do they introduce, and how would you manage it?

TODO

**D5. Recovery.** A teammate says "I ran `git reset --hard` and lost a day's work". What questions do you ask first, and what will you try, in order?

TODO

---

## Declaration

- **AI assistance used:** yes
- **If yes, which tool and for what:** ChatGPT – explanations of Git concepts, practical command guidance and assistance in preparing the lab summary.

I confirm that the command outputs included in this report are from my terminal, and I will add the remaining actual outputs as I complete the corresponding exercises.
