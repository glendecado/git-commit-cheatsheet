# Git Commands & Common Flags Cheat Sheet

## 1. `git branch`

Manage branches.

  Flag               Meaning
  ------------------ ------------------------------------
  `-a`               Show all branches (local + remote)
  `-r`               Show only remote branches
  `-l`               List branches (default behavior)
  `-d`               Delete a merged branch
  `-D`               Force delete a branch
  `-m`               Rename a branch
  `-M`               Force rename a branch
  `-c`               Copy a branch
  `-C`               Force copy a branch
  `--show-current`   Show the current branch name

**Example**

``` bash
git branch -a
git branch -d feature
git branch -m old-name new-name
```

## 2. `git checkout`

Switch branches or restore files.

  Flag         Meaning
  ------------ -----------------------------------------------------
  `-b`         Create and switch to a new branch
  `-B`         Force create/reset a branch and switch to it
  `--track`    Create a branch that tracks a remote branch
  `--detach`   Check out a commit without a branch (detached HEAD)

``` bash
git checkout master
git checkout -b feature
git checkout --track origin/ui-redesign
```

## 3. `git switch`

  Flag         Meaning
  ------------ -----------------------------------
  `-c`         Create and switch to a new branch
  `-C`         Force create/reset and switch
  `--track`    Track a remote branch
  `--detach`   Detached HEAD

``` bash
git switch master
git switch -c feature
git switch --track origin/ui-redesign
```

## 4. `git commit`

  Flag          Meaning
  ------------- -----------------------------------------------------
  `-m`          Commit message
  `-a`          Stage tracked files automatically before committing
  `--amend`     Edit the last commit
  `--no-edit`   Amend without changing the message

``` bash
git commit -m "Fix login"
git commit -a -m "Quick fix"
git commit --amend
```

## 5. `git push`

  Flag                   Meaning
  ---------------------- ------------------------
  `-u`                   Set upstream branch
  `-f`                   Force push
  `--force`              Force push
  `--force-with-lease`   Safer force push
  `--all`                Push all branches
  `--tags`               Push all tags
  `--delete`             Delete a remote branch

``` bash
git push -u origin feature
git push --force
git push origin --delete feature
```

## 6. `git pull`

  Flag            Meaning
  --------------- -------------------------
  `--rebase`      Rebase instead of merge
  `--ff-only`     Only fast-forward merge
  `--no-rebase`   Always merge

``` bash
git pull --rebase
git pull --ff-only
```

## 7. `git fetch`

  Flag        Meaning
  ----------- --------------------------------
  `--all`     Fetch every remote
  `--prune`   Remove deleted remote branches
  `--tags`    Fetch tags

``` bash
git fetch --all
git fetch --prune
```

## 8. `git clone`

  Flag                Meaning
  ------------------- -------------------------
  `--branch`          Clone a specific branch
  `--depth`           Shallow clone
  `--single-branch`   Clone only one branch
  `--recursive`       Clone submodules too

``` bash
git clone --branch develop URL
git clone --depth 1 URL
```

## 9. `git log`

  Flag           Meaning
  -------------- -----------------------------
  `--oneline`    One commit per line
  `--graph`      Draw the branch graph
  `--decorate`   Show branch/tag names
  `--all`        Show all branches
  `-p`           Show changes in each commit
  `--stat`       Show file statistics

``` bash
git log --oneline --graph --decorate
```

## 10. `git diff`

  Flag            Meaning
  --------------- ------------------------
  `--staged`      Compare staged changes
  `--cached`      Same as `--staged`
  `--stat`        Show summary
  `--name-only`   Show only file names

``` bash
git diff
git diff --staged
```

## 11. `git status`

  Flag          Meaning
  ------------- ---------------------
  `-s`          Short output
  `-b`          Show current branch
  `--ignored`   Show ignored files

``` bash
git status -s
```

## 12. `git restore`

  Flag         Meaning
  ------------ -----------------------------
  `--staged`   Unstage files
  `--source`   Restore from another commit
  `-p`         Restore interactively

``` bash
git restore --staged app.js
```

## 13. `git reset`

  Flag        Meaning
  ----------- ------------------------------------------
  `--soft`    Keep staged changes
  `--mixed`   Keep working directory changes (default)
  `--hard`    Discard all changes
  `--keep`    Keep local modifications when possible

``` bash
git reset --soft HEAD~1
git reset --hard HEAD
```

## 14. `git merge`

  Flag          Meaning
  ------------- ------------------------------
  `--no-ff`     Always create a merge commit
  `--ff-only`   Only fast-forward merge
  `--abort`     Cancel a merge in progress

``` bash
git merge feature
git merge --abort
```

## 15. `git rebase`

  Flag           Meaning
  -------------- ------------------------------------
  `-i`           Interactive rebase
  `--continue`   Continue after resolving conflicts
  `--abort`      Cancel the rebase
  `--skip`       Skip the current commit

``` bash
git rebase -i HEAD~3
git rebase --continue
```

## Notes

Git has over 150 commands and hundreds of flags. This cheat sheet covers
the most commonly used commands and options you'll use in day-to-day
development.
