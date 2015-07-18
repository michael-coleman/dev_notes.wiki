[back to home](Home.md) | [back to git](git.md)

# merging

******

## Basic merging

* git-scm.com / book - <https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging>

******

## fast forwarding and rebase

* Michael Marner tutorial explanation - Ep4 start at minute 6 (first 6 minutes - mostly irrelevant)

******

## Merge conflicts

* random article - not sure if any good - <http://www.git-tower.com/learn/git/ebook/command-line/advanced-topics/merge-conflicts#start>

### Configuring and using vimdiff as git mergetool

**Note** when you are in a merge conflict `git difftool` does nothing - if you want a graphical aid to represent the conflict you need to use `git mergetool`.  
Note, by default git is already configured to use `vimdiff` as a 4 way diff - you dont have to configure anything!  
Similar to the [git difftool situation](git-diff.md#markdown-header-viewing-diffs-with-vimdiff) You may want to explicitly configure a tool to get rid of the prompt and the "mergetool is not configured message" - but otherwise it works nicely by default!
 
 
* good beginner intro - <http://www.rosipov.com/blog/use-vimdiff-as-git-mergetool/>




******
