<p align="center">
  <a href="https://topmate.io/codewithayaan/new/wMSkSWH5su">
    <img src="https://github.com/user-attachments/assets/2f2744d7-3852-4072-b95d-db813b373ea0" alt="thumbnail" width="100%" />
  </a>
</p>



# Git at Work --- Step-by-Step Deep Dive

A practical guide to using Git in a team: how to branch, sync, commit,
push, release, hotfix and undo without losing anyone's work.

The Git commands were run in throwaway repositories on Git 2.54, with a
second clone acting as the teammate. Anything that was not run (GitHub
rulesets, CODEOWNERS, GitHub Actions) is marked.

The key principle:

> **Rewrite history only while it is yours alone. Once other people have
> a commit, add new commits on top of it instead.**

``` mermaid
flowchart LR
    A["Branch from origin/main"] --> B["Small, clear commits"]
    B --> C["Sync with main daily"]
    C --> D["Pull request"]
    D --> E{"Approved and tests pass?"}
    E -->|No| B
    E -->|Yes| F["Merge to main"]
    F --> G["Tag the release"]
    G --> H{"Live bug?"}
    H -->|Yes| I["Hotfix from the tag"]
    I --> J["Same fix back to main"]
```

The 8 steps covered here:

``` text
1. Branch from fresh main
2. Sync with main daily
3. Write clear commits
4. Force push safely
5. Protect the main branch
6. Tag every release
7. Hotfix from the tag
8. Undo with revert
```

------------------------------------------------------------------------

# 1. The Four Places Your Code Lives

Most Git confusion goes away once you know which place a command changes.

| Place | What it is | Moves there with |
|---|---|---|
| Working tree | The files you edit | Your editor |
| Index (staging area) | What the next commit will contain | `git add` |
| Local branch | Your commits | `git commit` |
| Remote branch | What the team sees | `git push` |

There is one more thing that surprises people. `origin/main` is **not** the
live state of the server. It is your local copy of it from the last
`git fetch`. Fetching updates that copy and never touches your files.

``` mermaid
flowchart LR
    W["Working tree"] -->|git add| I["Index"]
    I -->|git commit| L["Local branch"]
    L -->|git push| R["Remote branch"]
    R -->|git fetch| O["origin/main<br/>your local copy"]
    O -->|"git rebase or git merge"| L
```

`git pull` is `git fetch` followed by a merge or a rebase. Running the two
parts yourself lets you look before anything changes.

------------------------------------------------------------------------

# 2. Step 1 --- Branch From Fresh Main

## 2.1 The Wrong Way

``` sh
# you are on feature/new-cart
git switch -c fix/otp
# PR: 3 commits, 2 of them are cart work
```

A new branch starts from **the commit you are on**. If that is your
half-built cart, the cart comes along and goes live with the fix.

## 2.2 The Right Way

``` sh
git fetch origin
git switch --no-track -c fix/otp origin/main
# PR: 1 commit, only the fix
```

This works from any branch, and you do not need to update your local
`main` first.

Before you open the PR, check what is in it:

``` sh
git log --oneline origin/main..HEAD
```

## 2.3 Why `--no-track`?

Without it, Git sets `origin/main` as the upstream of the new branch,
because you started from a remote branch. Then `git status` compares you
with main, and a plain `git push` refuses or, with
`push.default=upstream`, targets main. With `--no-track` there is no
upstream until your first push:

``` sh
git push -u origin fix/otp
```

## 2.4 Already Branched From the Wrong Place?

You do not need to start again. Move only your own commits:

``` sh
git rebase --onto origin/main feature/new-cart fix/otp
```

Read it as: take the commits on `fix/otp` that are not on
`feature/new-cart`, and put them on `origin/main`. In the test the branch
went back to exactly one commit, and the cart file was gone from it.

## 2.5 Branch Names

| Prefix | Use it for | Starts from |
|---|---|---|
| `feature/` | Something new | `origin/main` |
| `fix/` | A normal bug | `origin/main` |
| `hotfix/` | Live is broken now | The live tag |

------------------------------------------------------------------------

# 3. Step 2 --- Sync With Main Daily

## 3.1 The Wrong Way

``` sh
# after three weeks alone on a branch
git merge origin/main
# CONFLICT in cart.js
# CONFLICT in order.js
# ... and 29 more files
```

The longer a branch lives, the more both sides change, and the less you
remember about your own side.

## 3.2 The Right Way

``` sh
git fetch origin
git rebase origin/main
# went wrong? go back to where you started:
git rebase --abort
```

``` mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch fix-otp
    commit id: "your fix"
    checkout main
    commit id: "C"
    commit id: "D"
    checkout fix-otp
    merge main id: "sync with merge"
```

The diagram shows a sync by **merge**: main's new commits come in through
one extra merge commit. A **rebase** would replay "your fix" on top of D
instead, as a new commit with a new hash.

## 3.3 Rebase or Merge?

| Situation | Use | Why |
|---|---|---|
| Only you use the branch | Rebase | Clean, straight history |
| Others have pulled the branch | Merge main into it | Their copies keep working |
| `main` itself | Never rebase it | Everyone has it |

After a rebase, a branch you already pushed needs a force push, because
the hashes changed. Step 4 shows the safe way.

## 3.4 Fixing a Conflict

``` text
<<<<<<< HEAD
expiry = 300
=======
expiry = 5 * 60
>>>>>>> Fix OTP expiry
```

1.  Open the file and decide what the final code should be. It is often a
    mix of both sides.
2.  Remove all three marker lines.
3.  Run the tests. Code with no markers can still be wrong.
4.  `git add <file>`, then `git rebase --continue` (or `git commit` for a
    merge).

**A trap:** in a rebase, "ours" and "theirs" are swapped compared with
what most people expect. Git is replaying your commits onto main, so
**ours is main** and **theirs is your commit**. In the test,
`git checkout --ours f.txt` during a rebase gave the upstream version.

## 3.5 The Same Conflict Again and Again?

``` sh
git config --global rerere.enabled true
```

Git records how you solved a conflict and replays it the next time the
same one appears. In the test the second merge filled in the earlier
answer by itself. It still stops so that you can check it.

------------------------------------------------------------------------

# 4. Step 3 --- Write Clear Commits

## 4.1 The Wrong Way

``` text
a41c9e2 final fix
7be0d13 fix 2
c90f5aa changes
18d2b7e fix
```

At 2 AM you have to open every commit to learn what it did.

## 4.2 The Right Way

``` sh
git commit -m "Fix OTP expiry to 5 min" \
  -m "It was 5 s. Ticket PAY-212"
```

The diff already shows **what** changed in the code. The message should
add what the diff cannot show:

| Part | Example |
|---|---|
| Subject: what changed, and where | `Fix OTP expiry to 5 min` |
| Body: why | `It was 5 s, so most users failed` |
| Body: link | `Ticket PAY-212` |

Keep one change in one commit. If the subject needs the word "and", it is
probably two commits. `git add -p` lets you stage one part of a file at a
time.

## 4.3 Finding a Change Later

| Question | Command |
|---|---|
| Which commit talks about OTP? | `git log --oneline --grep=OTP` |
| When was this text added or removed? | `git log -S "expiry" -- otp.js` |
| Who last changed line 40? | `git blame -L40,40 otp.js` |
| Which commit broke it? | `git bisect` |

## 4.4 Let `bisect` Find the Bad Commit

``` sh
git bisect start HEAD v1.3.0     # bad first, then good
git bisect run npm test
git bisect reset
```

Bisect tests the commit in the middle, throws away half, and repeats. A
thousand commits need about 10 tests. The script must exit with 0 for
good and a code from 1 to 127 for bad, except 125, which means "skip this
commit". In the test repo, `bisect run` with a small check script named
the right commit out of 8. (The `npm test` version above was not run.)

This is one more reason for small commits: bisect can only point to a
commit, not to a line inside it.

------------------------------------------------------------------------

# 5. Step 4 --- Force Push Safely

## 5.1 The Wrong Way

``` sh
git commit --amend
git push --force
```

`--force` means "make the remote look like mine", whatever is there. In
the test, the teammate's test file disappeared from the branch, and Git
printed no warning about it.

## 5.2 The Right Way

``` sh
git commit --amend
git push --force-with-lease
# ! [rejected]        fix/otp -> fix/otp (stale info)
```

``` mermaid
sequenceDiagram
    participant Y as You
    participant R as Remote branch
    participant T as Teammate
    Y->>R: push fix/otp
    T->>R: push a new test
    Y->>Y: amend your commit
    Y->>R: push --force-with-lease
    R-->>Y: rejected, stale info
    Y->>R: fetch
    R-->>Y: the teammate's test
    Y->>Y: rebase on top of it
    Y->>R: push --force-with-lease
    R-->>Y: accepted
```

The lease compares the remote branch with **your last fetch** of it. If
they differ, someone pushed, and Git stops.

## 5.3 The Hole in the Lease

If you fetch without looking, your copy is up to date again and the lease
passes. Many editors fetch in the background, so this can happen without
you typing anything. In the test, `--force-with-lease` after a fetch
overwrote the teammate's commit.

``` sh
git push --force-with-lease --force-if-includes
# rejected: remote ref updated since checkout
```

`--force-if-includes` also checks that you have actually taken the remote
commits into your branch. To make it the default:

``` sh
git config --global push.useForceIfIncludes true
```

## 5.4 Rejected: What Now?

``` sh
git fetch origin
git log --oneline HEAD..origin/fix/otp   # what did they add?
git rebase origin/fix/otp                # put your work on top
```

If you amended a commit that was already pushed, the old version of it is
in that list too, and the rebase may stop on it. Use
`git rebase -i origin/fix/otp` and keep only the commits you want.

## 5.5 Already Overwrote Someone's Work?

The commits still exist, in more than one place:

1.  **The teammate's clone.** Ask them not to pull. They run
    `git branch rescue` on their copy and push that. In the test their
    clone still had the exact commit.
2.  **Your own reflog**, if you had fetched it:
    `git reflog show origin/fix/otp`.
3.  **The push output**, which prints the old and new hash.

------------------------------------------------------------------------

# 6. Step 5 --- Protect the Main Branch

## 6.1 The Wrong Way

``` sh
git switch main
git commit -am "quick fix"
git push
# accepted: no review, no tests
```

"We all know not to do that" works until a busy Friday.

## 6.2 The Right Way

On GitHub: Settings, Rules, Rulesets, New branch ruleset, target the
default branch. (Not run here.)

| Rule | What it stops |
|---|---|
| Require a pull request | Direct pushes |
| Require 1 approval | Code nobody else has seen |
| Require status checks to pass | Merging red builds |
| Block force pushes | Rewritten history on main |
| Restrict deletions | Losing the branch |

Look at the bypass list too. If admins are on it, the rule does not
protect you from a tired admin.

## 6.3 Two Details Teams Miss

**A required check needs a name GitHub has already seen.** Run the
workflow once, then pick it from the list.

**Two green PRs can break main together.** Each one passed against an
older main. "Require branches to be up to date" fixes this but makes
people wait in line. A merge queue, where your plan has it, tests them in
order for you.

## 6.4 CODEOWNERS

``` text
# .github/CODEOWNERS  (not run here)
*              @your-org/backend
/payments/     @your-org/payments
/migrations/   @your-org/database
```

The **last** matching line wins, so put the general rule first. It only
blocks a merge if "Require review from Code Owners" is on.

## 6.5 Squash, Merge or Rebase Button?

| Button | Main gets | Good when |
|---|---|---|
| Squash | One commit per PR | PRs are small, commits inside are messy |
| Merge commit | All commits plus a merge | You want to keep each commit |
| Rebase | All commits, no merge | Every commit is clean and works alone |

Pick one for the team. It also decides how you undo a PR in step 8.

------------------------------------------------------------------------

# 7. Step 6 --- Tag Every Release

## 7.1 The Wrong Way

``` sh
# we deployed "main" on Tuesday, or was it Wednesday?
git log --oneline | head -40
```

A branch moves, so "we deployed main" stops being true after the next
merge.

## 7.2 The Right Way

``` sh
git tag -a v1.4.0 -m "Release 1.4.0"
git push origin v1.4.0

# what is in this release?
git log --oneline v1.3.0..v1.4.0
```

A normal `git push` does **not** send tags. The test confirmed it: after
pushing main, the tag was still missing on the remote.

## 7.3 Annotated or Lightweight?

| | `git tag -a v1.4.0` | `git tag v1.4.0` |
|---|---|---|
| Stores who, when and a message | Yes | No |
| Used by plain `git describe` | Yes | No |
| Use for | Releases | Private bookmarks |

## 7.4 Never Move a Tag

If v1.4.0 is wrong, release v1.4.1. When you move a tag, people who
already have the old one keep it, because a normal fetch does not replace
existing tags. Then two people say "v1.4.0" and mean different code.

## 7.5 Show the Version in the App

``` sh
git describe --tags
# on the tag:        v1.4.0
# 2 commits later:   v1.4.0-2-g3f9c1ab
```

Put that into the build and return it from `/health`. Now the running
server tells you which commit it is. In CI, fetch the tags first
(`fetch-depth: 0` in `actions/checkout`), or `describe` has nothing to
find. (CI part not run here.)

## 7.6 Which Number?

| Change | From 1.4.0 to | Example |
|---|---|---|
| Bug fix only | 1.4.1 | Tax rounding |
| New, nothing breaks | 1.5.0 | A new optional field |
| Old clients break | 2.0.0 | A field removed |

------------------------------------------------------------------------

# 8. Step 7 --- Hotfix From the Tag

## 8.1 The Wrong Way

``` sh
git switch main
git commit -am "Fix tax rounding"
# deploy main: 1 fix + 12 untested changes
```

Main is ahead of what users have. Deploying it to fix one bug releases
everything else too.

## 8.2 The Right Way

``` sh
git switch -c hotfix/tax v1.4.0
git commit -am "Fix tax rounding"
git tag -a v1.4.1 -m "Fix tax"
git push origin hotfix/tax v1.4.1

git switch main
git cherry-pick -x hotfix/tax
```

``` mermaid
gitGraph
    commit id: "release" tag: "v1.4.0"
    branch hotfix-tax
    commit id: "fix tax" tag: "v1.4.1"
    checkout main
    commit id: "unreleased 1"
    commit id: "unreleased 2"
    commit id: "fix tax (copy)"
```

`-x` adds "cherry picked from commit ..." to the message, so the next
person can find the original. If `main` is protected, do the cherry-pick
on a branch from `origin/main` and open a PR.

## 8.3 Is the Fix on Main Yet?

If you forget to bring it back, the bug returns in v1.5.0. A cherry-pick
has a different hash, so searching for the hash does not help. Compare the
changes instead:

``` sh
git cherry main hotfix/tax
# + 8c1d...   not on main yet
# - 8c1d...   the same change is on main
```

If you had to solve a conflict during the cherry-pick, the change is no
longer identical and it can still show `+`. Then look for the `-x` line:

``` sh
git log main --grep="cherry picked from commit"
```

## 8.4 If the Bug Does Not Exist on Main

Sometimes main has already rewritten that code. Do not force the
cherry-pick. Write a test for the bug on main and check that it passes.

------------------------------------------------------------------------

# 9. Step 8 --- Undo With Revert

## 9.1 The Wrong Way

``` sh
git reset --hard HEAD~1
git push --force
```

Everyone who pulled still has the bad commit. The next person who pulls,
merges and pushes puts it back on main.

## 9.2 The Right Way

``` sh
git revert a41c9e2
# a merged PR (merge commit):
git revert -m 1 7be0d13
git push
```

A revert is a new commit with the opposite change. It is a normal push,
nobody has to repair their copy, and the log shows what happened.

`-m 1` means "keep the first parent", which is main as it was before the
merge. Without it Git refuses to revert a merge commit, and the test
confirmed that. A **squash-merged** PR is a normal commit, so it needs no
`-m`.

``` mermaid
flowchart TD
    A{"Is it committed?"} -->|No| B["git restore file"]
    A -->|Yes| C{"Is it pushed?"}
    C -->|No| D["git reset --soft HEAD~1"]
    C -->|Yes| E{"Is it a merge commit?"}
    E -->|No| F["git revert hash"]
    E -->|Yes| G["git revert -m 1 hash"]
```

`git restore file` throws your edit away for good. It was never
committed, so the reflog cannot bring it back.

## 9.3 Merging the Same Branch After a Revert

This one catches experienced people. You revert a merged PR, fix the bug
on the same branch, and merge it again. Only the **new** commits arrive.
The original work is still missing, because Git sees those commits as
already merged. In the test, merging the same branch again printed
"Already up to date".

Revert the revert first, then merge the fix:

``` sh
git revert <hash of the revert commit>
```

## 9.4 Revert Does Not Undo Data

A code revert does not roll back a migration, sent emails or changed rows.
If the bad release included a migration, check that the old code works
with the new schema before you revert.

A pushed secret is not undone either. It stays in the history, so replace
the key first and clean up after.

## 9.5 The Safety Net: Reflog

Git remembers where `HEAD` was, even after a hard reset:

``` sh
git reflog
# 3f9c1ab HEAD@{0}: reset: moving to HEAD~1
# 9d2e7c4 HEAD@{1}: commit: Important

git branch saved 9d2e7c4
```

In the test this brought back a commit removed by `reset --hard`. Three
limits to know:

- It is local. A fresh clone has an empty history of moves.
- By default Git keeps entries for 90 days, or 30 days for commits that
  no branch can reach.
- It only knows commits. Work you never committed is not there.

------------------------------------------------------------------------

# 10. A Setup Worth Having

``` sh
git config --global fetch.prune true
git config --global rerere.enabled true
git config --global push.useForceIfIncludes true
git config --global merge.conflictStyle zdiff3
```

| Setting | What it does |
|---|---|
| `fetch.prune` | Removes local copies of deleted remote branches |
| `rerere.enabled` | Remembers how you solved a conflict |
| `push.useForceIfIncludes` | Closes the hole in `--force-with-lease` |
| `merge.conflictStyle zdiff3` | Also shows the original code in a conflict |

`zdiff3` needs Git 2.35 or newer.

------------------------------------------------------------------------

# 11. The Git Checklist

Copy this into your team's docs.

**Start**
- [ ] I fetched, and branched from `origin/main`
- [ ] The branch is for one task
- [ ] `git log origin/main..HEAD` shows only my commits

**Every day**
- [ ] I synced with main
- [ ] I ran the tests after solving a conflict
- [ ] Each commit has one change, and the message says why

**Push**
- [ ] I use `--force-with-lease`, never `--force`
- [ ] I do not rewrite a branch other people have pulled

**Main**
- [ ] A PR, an approval and passing tests are required
- [ ] Force push and deletion are blocked
- [ ] The bypass list is empty or very short

**Release**
- [ ] The deployed commit has an annotated tag, and the tag is pushed
- [ ] `/health` shows the version

**Hotfix and undo**
- [ ] The hotfix started from the live tag
- [ ] The fix is on main too
- [ ] Shared history is undone with `git revert`

------------------------------------------------------------------------

# 12. Interview Questions

**Q1. What is the difference between merge and rebase?** Merge joins two
histories with a merge commit and changes no existing commit. Rebase
replays my commits on a new base, so they get new hashes. I rebase a
branch only I use, and merge when others share it.

**Q2. Why is `--force-with-lease` safer than `--force`?** It pushes only
if the remote branch is still where I last saw it. If a teammate pushed,
it is rejected. A background fetch can weaken that, so I add
`--force-if-includes`.

**Q3. A bad PR is on main. Reset or revert?** Revert. Others already have
the commit, so a reset needs a force push and their next push can bring it
back. For a merge commit I use `git revert -m 1`.

**Q4. You reverted a merge, fixed the branch and merged again. Why is the
code missing?** Git treats the old commits as already merged, so only the
new ones came in. I revert the revert first.

**Q5. How do you fix production when main has unfinished work?** I branch
from the live tag, fix only that bug, tag a patch version and deploy it.
Then I cherry-pick the fix to main so it does not come back.

**Q6. You ran `git reset --hard` and lost a commit. Can you get it back?**
Yes, if it was committed. I find the hash in `git reflog` and make a branch
on it. Changes that were never committed are gone.

------------------------------------------------------------------------

# 13. Quick Reference

``` text
Start a task          git fetch origin
                      git switch --no-track -c fix/otp origin/main
What is in my PR      git log --oneline origin/main..HEAD
Wrong starting point  git rebase --onto origin/main old-branch my-branch
Sync my branch        git rebase origin/main       (--abort to go back)
Sync a shared branch  git merge origin/main
Search messages       git log --oneline --grep=OTP
Search code history   git log -S "text" -- file
Find the bad commit   git bisect start HEAD v1.3.0
Safe force push       git push --force-with-lease --force-if-includes
Tag a release         git tag -a v1.4.0 -m "..."  + git push origin v1.4.0
Release contents      git log --oneline v1.3.0..v1.4.0
Start a hotfix        git switch -c hotfix/tax v1.4.0
Fix back to main      git cherry-pick -x hotfix/tax
Is it on main?        git cherry main hotfix/tax
Undo, not committed   git restore file
Undo, not pushed      git reset --soft HEAD~1
Undo, pushed          git revert hash              (-m 1 for a merge)
Lost a commit         git reflog, then git branch saved <hash>
```

> **Start from fresh main, keep branches short, never rewrite what others
> have, and always know which commit is live.**
