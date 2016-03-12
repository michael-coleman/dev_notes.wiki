[Back to home](Home) | [Back to git](git)

`git difftool`
================

How to preview the changes a merge would make using `difftool`
-----------------------------------------------------------------
i.e. how can I read - line by line - the changes that merging a branch will cause?

Im very suspicious the branch to be merged contains code that will break the app.  
If I run `git merge branch` its default behaviour is just to run all the diff's each commit contains - if no conflicts then what you end up with is simply source code that is now in an "after merge" state.  
If conflicts occur, then git refuses to merge and then prepares a modified version of the file with markers to indicate the conflict.  
So in essence what I want to be able to do is systematically walk over each commit and read what changes it will cause, line by line, similar to if I opened a text editor and wrote the code myself.  

    git difftool [--options] COMMIT...COMMIT [--] [<path>…]
                                     ^^^ note the 3 dots

> This form is to view the changes on the branch containing and up to the second 
<commit>, starting at a **common ancestor** of both COMMIT. "git diff A...B" 
is equivalent to "git diff $(git-merge-base A B) B". You can omit any one of 
COMMIT, which has the same effect as using HEAD instead.

* Reference - <http://stackoverflow.com/a/4944548/4668401>
* Deep stuff - from the same question as above - <http://stackoverflow.com/a/6884809/4668401>

--------------------------------------------------------------------------------

Viewing diffs with vimdiff
----------------------------

Git will use vimdiff by default - with no config required, e.g. if you run

```
git difftool [--staged | --HEAD] 
```
it will default to using `vimdiff` anyway!  
Note: if you are in a merge conflict above command wont do anything

There are a couple of worthwhile additions to this setup however, e.g.:
.  

### explicitly configure git so that `vimdiff` is used when `git difftool` is run

when you run `git difftool [--staged]` and you havent configured a difftool, git gives you a prompt with a bunch of guff

> This message is displayed because 'diff.tool' is not configured.
> blah blah...

to remove the message, simply run
```
git config diff.tool vimdiff
```
or use the `--global` flag or whatever it is to update the user level setting

* source - <http://stackoverflow.com/a/3713803/4668401>


however, you will still be prompted with:
```
Viewing (1/1): 'text.txt'
Launch 'vimdiff' [Y/n]: 
2 files to edit
```

------

### Configure git to use `vimdiff` as the *default* format for diffing - **not recommended**
this is only really here for reference purposes

* how to guide - <https://technotales.wordpress.com/2009/05/17/git-diff-with-vimdiff/>

Not recommended as 

* its a bit hacky i.e. yuo need to rewrite to achieve syntax highlighting
* you lose auto completion on options e.g. `git diff --stag`(pressing `tab` would normally autocomplete)
* difficult to setup and implement in a build script
* you simply get this with `git difftool` anyway!
* you lose the regular diff option