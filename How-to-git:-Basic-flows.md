I've gathered here some "git flows" you may want to know when using git from a unix shell:

_(This Wiki is on-going and will be updated once a while, or per demand for a specific flow.)_

### Pushing my code to a remote repo
Suppose you have written some code and you want to commit & push this code to the repo.
(This assume you already applied "Spartanizer" on your code, did Cleanup and ran 'mvn test' on your local host successfully)

0. If your code is written in a new file you first need to start tracking it. do this with git add: **git add new_file_name**.

1. See what's changed before commiting - use **git diff** for seeing what you deleted (in red) and what's added (in green).

2. Add the "diff" to the future commit by using: **git add filename_that_hold_the_diff** (you can write here multiple files)

2. Verify that ONLY the files you changed will be part of your commit - do this with: **git status**
(only changes to files in green will be commited)


3. Commit with: **git commit** 
(don't forget to add issue number inside the commit msg)

4. [optional] See your commits msg with: **git log -1**

5. [optional] See your commit (actual code): **git show**

6. Minimize risk for conflicts when pushing by pulling the remote commits to your local host with: **git pull --rebase**
(This command downloads all repo's commits to your local host and then tries to put your commits ON TOP of them.
The advantage of using this method instead of a "straight" 'git push' is that we can fix conflicts before pushing to the remote repo. While conflicts made by 'git push' require another commit - merge commit. clarification: There can also be conflicts when using 'git pull --rebase' if someone else pushed its code in the time between your 'git pull --rebase' and 'git push')

7. Fix conflicts: If git tells you there are conflicts, use **git status** to see what files require fixing. (or by using **git diff**)
In these files look for strings: ">>>", "<<<". The code between "HEAD" and "===" is the "old code". The code between the "===" and your commit title is your code. Decide what to erase/keep but anyway - make sure only **code** is left in this files and nothing other. So all those automatically added strings like ">>>", "===", ">>>", "HEAD", commit title - should be deleted.
Once done, git add this file with: **git add file_name**

8. If previous stage was irrelevant for you (there were no conflicts) skip this stage, else- you need to continue rebase until no more conflicts. Do this with **git rebase --continue**

9. After all conflicts were fixed and we are based, we are good to go - push your commits with **git push** and that's it.

10. [optional] As already mentioned, conflicts may apply also in this stage, although chances are low.
If there are conflicts, act the same as described in 9 but this time after all conflicts fixed and files were added with **git add**, use **git commit** to apply the "merge-commit". After merge commit is ready, "re-push" with **git push**.

**Note**: if you did something wrong (before pushing) - stay calm! For some of the common git commands there is an "abort" command.
So if for example, your getting too many conflicts when using '**git pull --rebase**' and don't want to handle it by yourself, you can use **git rebase --abort** and return to the last "stable" phase.
