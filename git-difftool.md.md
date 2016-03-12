[Back to home](Home.md) | [Back to git](git.md)

`git difftool`
================

How to preview the changes a merge would make using `difftool`
-----------------------------------------------------------------
i.e. how can I read - line by line - the changes that merging a branch will cause?


To put it another way, Im very suspicious the branch to be merged contains code that will break the app.  
If I run `git merge branch` its default behaviour is just to run all the diff's each commit contains - if no conflicts then what you end up with is simply source code that is now in an "after merge" state.  
If conflicts occur, then git refuses to merge and then prepares a modified version of the file with markers to indicate the conflict.  
This sound crazy but I actually *want* conflicts to happen because at the moment its the only way I have to actually see what changes are being made to the code! 
The problem with this is obviously the conflict only represents a small portion of the code being merged.

So in essence what I want to be able to do is systematically walk over each commit and read what changes it will cause, line by line, similar to if I opened a text editor and wrote the code myself.  

## Possible solutions Ive thought of myself

### 1.  just read the commits from the branch?
The problem is each commit in isolation won't

* show the net effect of what a file will look like after a series of commits are applied. In other words if you look at commit #9 its impossible to know what its purpose of function is without considering it was actually a block of code appended to code added in commit #3 - but youve forgotten what commit #3 did by the time you get to commit #9.
* show the new changes in a amongst the existing code - so you can actually read the result as if it were a normal file.

### 2. partially complete the merge enough to change the underlying files - then abort

e.g. something like

    git merge --no-commit --no-ff branchname

then you have the new code base and you can go see what the code looks like and even run it and if unhappy abort with `git merge abort`

 but the problem with that is how do you easily find the newly introduced code ?

Im wondering if there is a command to diff between the existing state and what the code would look like if you performed the merge, something like:

    git difftool HEAD..<tip_of_branch_to_be_commited>


--------------------

# Solution !!

This does exactly what is asked <http://stackoverflow.com/a/4944548/4668401>


> git difftool [--options] <commit>...<commit> [--] [<path>…]
This form is to view the changes on the branch containing and up to the second <commit>, starting at a common ancestor of both <commit>. "git diff A...B" is equivalent to "git diff $(git-merge-base A B) B". You can omit any one of <commit>, which has the same effect as using HEAD instead.