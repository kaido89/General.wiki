git reset --soft HEAD@{1}

revert previous change
git reset --soft HEAD~2
git push -u origin master --force


# Rebase GIT after PR
git remote add central https://github.com/REPOOWNER/RENAME.git
git fetch central master
git rebase central/master
git branch NEW_FEATURE
git checkout NEW_FEATURE
git push -u origin NEW_FEATURE