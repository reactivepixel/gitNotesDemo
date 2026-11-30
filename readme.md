# Git Notes

```
git init								# Initializes hte repo
git add <fileName>						# adds a single file
git commit -m "<msg>"					# inline commit with message
git status								# oops im lost
git log									# list of commits, q to quit
git checkout -b <branchName>			# move to new branch
git checkout <branchName>				# move to target branch
git merge <branchName>					# merge target into current branch
git reset --hard						# go back to target commit id or tag name
git remote add origin <url>				# supplied by github.com from a new empty repo
git tag -a '<ver>' -m "<msg>"			# followes semver.org
git reflog								# last few git commands
clear									# clear the terminal from prev commands
```