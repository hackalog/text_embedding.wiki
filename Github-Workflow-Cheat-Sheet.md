Here are some common tasks in git/github

### Starting the day
"Wait. Where was I? What was I doing?"
```
git branch         # check what branch I'm currently on; i.e. {my_branch}
git status         # anything I forgot to commit? If so...
git commit ...     # Commit work in progress
```

Wait. Didn't I do some work at home last night?
```
git checkout master     # leave whatever branch I was on
git fetch origin        # Check for something new
git merge origin/master # If updates available, update!
```

Anything fun happening upstream?

```
git fetch upstream          # grab latest changes from upstream repo
git merge upstream/master   # merge them into local copy of my form
git push origin             # push latest upstream changes to my forked repo
git branch --merged master # check for any merged branches that can be safely deleted
git branch -d {name_of_merged_branch} # delete the unneeded branches
```

Merge whatever happened in `master` into my development branch
```
git checkout {my_branch}
git merge master
git push origin {my_branch}
```
Now, get to work. 

## (Git) Life Rules
1. There are 2 possible uses for `master`:
*  the branch where I track someone's else's `upstream` repo, or
*  The repo/branch that other people track.
2. Always work on a branch: `git checkout -b my_branch_name`
3. Never push to `master`. Always work on a branch and do a pull request.
4. If you pushed it **anywhere**, don't `git rebase`
