Welcome to the gitDetails wiki!

**Delete the commit**
1.	#reset  
 a.	git reset --soft HEAD~1
2.	git reset --hard db5df2
3.	git add <files>
4.	git commit –amend
5.	git push origin HEAD:refs/for/master
**undo the last commit**
1.	git reset --soft HEAD~ 
To discard the last commit but not the changes to the files
1.	git commit –amend
2.	git reset @~ 
You want to nuke commit C and never see it again. You do this:
1.	git reset --hard HEAD~1
You want to undo the commit but keep your changes for a bit of editing before you do a better commit
1.	git reset HEAD~1
Merge conflict resolve gerrit
1.	git fetch
2.	git rebase origin/master
3.	// Do your changes – to resolve conflict
4.	git add <files for which conflict was resolved>
5.	git rebase --continue(merge conflict)
6.	git commit --amend 
git difference 
1.	git diff --name-only HEAD~10 HEAD~5

Import git diff (make sure branch are same)
git diff >> sat.diff
patch < sat.diff

