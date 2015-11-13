This project (like angular/angular) doesn't do simple merges, so **don't push GitHub's green button!**

Instead, follow a procedure like this one. (These notes are based on Ward's setup. Many other
possibilities exist, but this one seems reasonable and it works for him.)

**WARNING:** These instructions haven't been tested yet. Kathy plans to test them and
expand on them soon.

## One-time setup: Create a repo just for merging

You probably already have a repo for editing,
but create another for merging.
You'll edit its local git configuration
to make merging easier.

1. Create a local copy of the angular/angular.io repo.
[PENDING: put explicit directions here. Give it a mergerific name.]

2. Edit the **local** git configuration file (not the global one):
  ```
cd <your copy of the mergerific angular.io repo>
vim .git/config  # Use your favorite editor
```

3. Remove the `[remote "origin"]` entry. [PENDING: check!]

4. Add the following: [PENDING: check indentation]
  ```
[remote "upstream"]
  url = https://github.com/angular/angular.io.git
    fetch = +refs/heads/*:refs/remotes/upstream/*
    fetch = +refs/pull/*/head:refs/remotes/upstream/pr/*
[branch "master"]
    remote = upstream
  merge = refs/heads/master
[alias]
  # Add a GitHub pull request to your local repo and checkout
  # Usage: git pr 123 (where 123 is the pull request number)
  #   Creates a new branch: pr-123 containing the contents of the pull request
  #   Replaces "git checkout upstream/pr/123 && git checkout -b pr-123"
  pr = "!f() { git fetch upstream refs/pull/$1/head:pr-$1; git checkout pr-$1; } ; f"
  # Do the "fetch upstream && rebase upstream master" dance
  # Usage: git voodoo
  voodoo = "!f() { git fetch upstream; git rebase upstream/master; } ; f"
```

At the end, your `.git/config` file should look something like this:

```
[core]
  repositoryformatversion = 0
  filemode = false
  bare = false
  logallrefupdates = true
  symlinks = false
  ignorecase = true
  hideDotFiles = dotGitOnly
[remote "upstream"]
  url = https://github.com/angular/angular.io.git
    fetch = +refs/heads/*:refs/remotes/upstream/*
    fetch = +refs/pull/*/head:refs/remotes/upstream/pr/*
[branch "master"]
    remote = upstream
  merge = refs/heads/master
[alias]
  # Add a GitHub pull request to your local repo and checkout
  # Usage: git pr 123 (where 123 is the pull request number)
  #   Creates a new branch: pr-123 containing the contents of the pull request
  #   Replaces "git checkout upstream/pr/123 && git checkout -b pr-123"
  pr = "!f() { git fetch upstream refs/pull/$1/head:pr-$1; git checkout pr-$1; } ; f"
  # Do the "fetch upstream && rebase upstream master" dance
  # Usage: git voodoo
  voodoo = "!f() { git fetch upstream; git rebase upstream/master; } ; f"
```

NOTE: Kathy's default values for `filemode`, `symlinks`, and `precomposeunicode` were different.
That might not matter.

## Merge away

Sync your local repo with the remote one.

```
git checkout master
git voodoo
```

(`git voodoo` is equivalent to `git fetch upstream` followed by `git rebase upstream/master`.
We probably overuse it in these instructions, but it's better to do it unnecessarily than
to forget to do it.)

Get the pull request files. For example, if the pull request # is 123:

```
git pr 123
```

(`git pr` is equivalent to `git checkout upstream/pr/123` followed by `git checkout -b pr-123`.)

If you need to change the commit message (e.g., `\nCloses #123`):
[PENDING: check why HEAD? unnecessary if you're on a branch?]

```
git commit -c HEAD --amend
```

Make sure your branch has the commits you expect for that PR!

```
git voodoo
git log -v
```

Push the change: [PENDING: be more opinionated about branch vs. master]

~~`git push upstream HEAD:master` (if we are in a detached HEAD) ... or~~

`git push upstream pr-123:master` (if we are using a branch)

Clean up.

```
git checkout master (discards the detached HEAD)
git voodoo
git branch -D pr-123(if using branch)
```

Then go to github and close the PR.
I think we might want to have a comment linking to where the PR was included.
