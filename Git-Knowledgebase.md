

# Git Help Articles:
_This is for important Git Article/Links storage._

***

## When Git Wont Stop Asking for Username:
https://www.freecodecamp.org/news/how-to-fix-git-always-asking-for-user-credentials/.  
***NOTE:*** This is a terrible fix, something else is going on, but this is the easiest fix for right now.


***

## Git Encounters Files That Should Have Been Pointers, But Werent:
One possible cause for this error is due to git LFS-related changes to .gitattributes that impacts already added files in a repo.

(I'm not sure of the exact steps to reproduce, but the issue seemed to occur when I touched a file that was newly affected by the .gitattributes that was previously committed as a non-LFS file that should now be an LFS file. The issue seemed aggravated by switching branches, or at least made it impossible to switch branches until the issue was resolved.)

1. Go to your main branch, and ensure there is nothing to commit with `git status`.

2. Force git to recheck and "reapply" git attributes changes.  
`git rm --cached -r .`         
`git reset --hard`   

3. Then make change to .gitattributes for perminant effect.   
`git rm --cached -r .`    
`git add -A`      
_**Warning:** Make sure in step 2 that there was nothing to commit, as the steps above will add any files that were not previously versioned_

4. Verify the results with `git status` (it should only have modified relevant files to become LFS pointers, i.e. files that can potentially cause the "encountered files that should have been pointers" error) and commit changes.

5. _Optionally_, merge/rebase this fix to all other branches if possible. Otherwise, this error could pop up again when switching to those branches. Note that it may be necessary to repeat the initial fix for each branch as per step 1 to be safe, though it could be ok just to commit the affected files.

_From:_ https://stackoverflow.com/questions/46704572/git-error-encountered-7-files-that-should-have-been-pointers-but-werent/57512696#57512696 


***

## Git Operations Result in error message `error: cannot spawn .git/hooks/pre-push: No such file or directory`:

This problem is most likely caused by some interruption in the git pre-push process (either PC crash, network interruption, etc) that causes some git files to get corrupted. The following steps should resolve the problem:
1. Open git terminal in repo in question
2. Navigate to the hooks directory with `cd .git/hooks`
3. Force remove the existing pre-push hook with `rm pre-push`
4. Force update Git LFS with `git lfs update --force`

_From:_ https://github.com/git-lfs/git-lfs/issues/2667