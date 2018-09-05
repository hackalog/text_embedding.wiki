Here are some common tasks in git/github

### Starting the day
"Wait. Where was I? What was I doing?"
```
git branch         # check what branch I'm currently on; i.e. {my_branch}
git status         # anything I forgot to commit? If so...
git commit ...     # Commit work in progress
```

Did I do work elsewhere?
```
git checkout master   # leave whatever branch I was on
git fetch origin      # Did I do work from home last night?
```

Anything happening upstream?

```
git fetch upstream          # grab latest changes from upstream
git merge upstream/master   # merge them into local copy of my form
git push origin             # push latest upstream changes to my forked repo
git branch --merged master # check for any merged branches that can be safely deleted
git branch -d {name_of_merged_branch} # delete the unneeded branches
```

Now, get back to work, merging whatever happened in master into my development branch
```
git checkout {my_branch}
git merge master
git push origin {my_branch}
```
Now, get to work. Remember these two rules:
1. Always work on a branch: `git checkout -b my_branch_name`
2. If you pushed it **anywhere**, don't `git rebase`