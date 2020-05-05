# Revert Previous change
```
git reset --soft HEAD@{1}
```
or
```
git reset --soft HEAD~2
git push -u origin master --force
```

# Rebase GIT after PR<br>
```
git remote add central https://github.com/ORIGINAL_REPO_OWNER/ORIGINAL_REPO.git
git fetch central master
git rebase central/master
git branch NEW_FEATURE
git checkout NEW_FEATURE
git push -u origin NEW_FEATURE
```

# Change to Previous git commit <br>
```
git checkout master
git reset --hard <old_commit_id>
git push -f origin master
```

# Rebase after PR from fork branch<br>
```
git remote add upstream https://github.com/upstream/repo.git
git pull --rebase upstream master
git push --force-with-lease origin master
```