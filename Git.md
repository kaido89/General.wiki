git reset --soft HEAD@{1}

revert previous change<br>
git reset --soft HEAD~2<br>
git push -u origin master --force<br>


# Rebase GIT after PR<br>
git remote add central https://github.com/ORIGINAL_REPO_OWNER/ORIGINAL_REPO.git<br>
git fetch central master<br>
git rebase central/master<br>
git branch NEW_FEATURE<br>
git checkout NEW_FEATURE<br>
git push -u origin NEW_FEATURE<br>

# Change to Previous git commit <br>
git checkout master<br>
git reset --hard <old_commit_id><br>
git push -f origin master<br>