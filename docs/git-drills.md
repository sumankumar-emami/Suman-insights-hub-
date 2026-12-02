# Week 1 Git Drills

## (a) Branch and Commit

```text
[drill/practice 52c49e6] feat: add conflict demo file
 1 file changed, 1 insertion(+)
 create mode 100644 docs/conflict-demo.txt
```

## (b) Fix a Wrong Commit Message (git commit --amend)

```text
[drill/practice 36254a6] docs: add conflict demo file for git drills
 Date: Wed Dec 2 20:07:12 2026 +0530
 1 file changed, 1 insertion(+)
 create mode 100644 docs/conflict-demo.txt
36254a6 docs: add conflict demo file for git drills
```

## (c) Resolve the Seeded Merge Conflict

```text
Auto-merging docs/conflict-demo.txt
CONFLICT (add/add): Merge conflict in docs/conflict-demo.txt
Automatic merge failed; fix conflicts and then commit the result.
[drill/practice 2bdef10] fix: resolve merge conflict in conflict-demo.txt
```

## (d) Undo a Commit (git revert)

```text
[drill/practice 67d54ee] Revert "chore: temporary commit to revert"
 Date: Wed Dec 2 20:07:48 2026 +0530
 1 file changed, 1 deletion(-)
 delete mode 100644 docs/mistake.txt
67d54ee Revert "chore: temporary commit to revert"
67f2fb0 chore: temporary commit to revert
```

## (e) Merge vs. Rebase (In My Own Words)

1. Both git merge and git rebase combine changes from one branch into another branch.
2. git merge keeps the full branching history intact and creates a new merge commit where both branches meet.
3. git rebase moves my commits onto the tip of the target branch, rewriting history into one clean, straight line.
4. Merge is safer for shared branches like dev and main because it never changes existing commit history.
5. Rebase is useful on my own feature branch to keep the commit log linear and easy to read before opening a PR.
