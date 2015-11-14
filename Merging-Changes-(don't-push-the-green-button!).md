This project (like angular/angular) doesn't do simple merges, so **don't push GitHub's green button!**

Instead, follow a procedure like this one. (These notes are based on Ward's setup. Many other
possibilities exist, but this one seems reasonable and it works for him.)

If you've already set up your merge repo, go straight to [Merge!](#merge)


## One-time setup: Create a repo just for merging

You probably already have a repo for editing,
but create another for merging.
You'll edit its local git configuration
to make merging easier.

1. Clone the angular/angular.io repo.
  ```
mkdir angular.io-MERGE
cd angular.io-MERGE
git clone https://github.com/angular/angular.io.git
```

2. Edit the **local** git configuration file (not the global one):
  ```
cd angular.io
vim .git/config  # Use your favorite editor
```

3. Change `origin` to `upstream` throughout the file.

4. Add aliases for `pr` and `voodoo`:

  ```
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
  bare = false
  logallrefupdates = true
  ignorecase = true
[remote "upstream"]
  url = https://github.com/angular/angular.io.git
  fetch = +refs/heads/*:refs/remotes/upstream/*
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

NOTE: You might have additional configuration, such as for `filemode`, `symlinks`,
and `precomposeunicode`.


## Merge!

**WARNING:** These instructions haven't been fully tested yet.

1. Sync your local repo with the remote one.
  ```
git checkout master
git voodoo
```

  (`git voodoo` is equivalent to `git fetch upstream` followed by `git rebase upstream/master`.
  We probably overuse it in these instructions, but it's better to do it unnecessarily than
  to forget to do it. Note that `git status`, and perhaps other commands, will be confused until
  you do that voodoo for the first time.)

2. Get the pull request files. For example, if the pull request # is 123:
  ```
git pr 123
```

  (`git pr` is equivalent to `git checkout upstream/pr/123` followed by `git checkout -b pr-123`.)

3. Edit the commit message, making sure it follows the
  [commit message guidelines](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit)
  and perhaps reflects messages for similar
  [pull requests](https://github.com/angular/angular.io/pulls?q=is%3Apr+is%3Aclosed).  
  [PENDING: is that right?]
  ```
git commit -c HEAD --amend
```

4. Make sure your branch has the commits you expect for that PR!  
  [PENDING: Give more guidance here. You'll see more than just that PR, so what
  exactly are you looking for? What do you do if there's a problem?]
  ```
git voodoo
git log -v
```

5. Push the change:
  ```
git push upstream pr-123:master
```

6. Clean up.
  ```
git checkout master
git voodoo
git branch -D pr-123
```

7. Go to https://github.com/angular/angular.io/pulls and close the PR.  
[PENDING: Recommend adding a comment linking to where the PR was included?]
