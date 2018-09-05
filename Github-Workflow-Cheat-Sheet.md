Here are some common tasks in git/github

### Starting the day
"Wait. Am I up to date on whatever has happened since last I sat down to code?"

Figure out where I was, :
```
git status            # anything I forgot to commit? If so, do a `git commit`
git branch            # check what branch I'm currently on; i.e. {my_branch}
git checkout master   # leave whatever branch I was on
git fetch origin      # check my own repo to make sure I didn't do work on my laptop last night
```
Now, check the upstream project (ideally, this repo)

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