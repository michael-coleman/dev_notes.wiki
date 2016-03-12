[Back to home](Home.md) | [Back to git](git.md)

`git difftool`
================

How to preview the changes a merge would make using `difftool`
-----------------------------------------------------------------
i.e. how can I read - line by line - the changes that merging a branch will cause?

Im very suspicious the branch to be merged contains code that will break the app.  
If I run `git merge branch` its default behaviour is just to run all the diff's each commit contains - if no conflicts then what you end up with is simply source code that is now in an "after merge" state.  
If conflicts occur, then git refuses to merge and then prepares a modified version of the file with markers to indicate the conflict.  
So in essence what I want to be able to do is systematically walk over each commit and read what changes it will cause, line by line, similar to if I opened a text editor and wrote the code myself.  

    git difftool [--options] <commit>...<commit> [--] [<path>…]
                                     ^^^ note the 3 dots

> This form is to view the changes on the branch containing and up to the second <commit>, starting at a **common ancestor** of both <commit>. "git diff A...B" is equivalent to "git diff $(git-merge-base A B) B". You can omit any one of <commit>, which has the same effect as using HEAD instead.