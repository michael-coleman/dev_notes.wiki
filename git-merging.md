[back to home](Home) | [back to git](git)

# merging

Configuring merge
--------------------

    git config merge.tool vimdiff
    git config merge.conflictstyle diff3
    git config mergetool.prompt false

This will set 

* `vimdiff` as the default merge tool
* display a common ancestor while merging
* and will disable the prompt to open the vimdiff.


---------------------------------
## Basic merging

* git-scm.com / book - <https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging>

------

## fast forwarding and rebase

* Michael Marner tutorial explanation - Ep4 start at minute 6 (first 6 minutes - mostly irrelevant)







-----------------------------------

## Merge conflicts

* random article - not sure if any good - <http://www.git-tower.com/learn/git/ebook/command-line/advanced-topics/merge-conflicts#start>

### Configuring and using vimdiff as git mergetool

* mergetool docs - <http://git-scm.com/docs/git-mergetool>

**Note** when you are in a merge conflict `git difftool` does nothing - if you
want a graphical aid to represent the conflict you need to use `git mergetool`.   
Similar to the [git difftool situation](git-diff) You may want to explicitly
configure a tool to get rid of the prompt.
 
 
* good beginner intro into using vimdiff to resolve merge conflict - <http://www.rosipov.com/blog/use-vimdiff-as-git-mergetool/>  
This briefly explains the commands needed to "pull" the changes from one of the `BASE`, `REMOTE` or `LOCAL` buffers into the bottom buffer(i.e. the file sitting in your working directory - which will be staged into the index when you run git add - or save from inside vimdiff)

### Dealing with merge conflict itself

When using `vimdiff` in a 4 way split mode, the bottom buffer represents the actual file in the working directory.  
e.g. from [this SO answer](http://stackoverflow.com/a/14905137/4668401)  
**Important Note:** If you need to exit out of the `vimdiff mergetool` but you havent fixed merge - **Dont save the file** - if you do git will automatically assume you fixed the conflict and stage the copy of the working directory file.  
 

>In any case, the bottom buffer contains the file you can actually edit—the one sitting in your working  
> directory.  
> You can make any changes you like; vim is showing you how it differs from each of the top   
> views, which are the areas that the automatic merge couldn't not handle. Pull changes from LOCAL if you  > don't want the REMOTE changes. Pull changes from REMOTE if you prefer those to the LOCAL changes. Pull  
> from BASE if you think both REMOTE and LOCAL are wrong. Do something completely different if you have a  > better idea! In the end, the changes you make here are the ones that will actually be committed.

#### How to pull the changes specified by `BASE`, `REMOTE` or `LOCAL`  into working file

as per rosipov.com article linked to above  

> move to the MERGED file (Ctrl + w, j), move your cursor to a merge conflict area  

I guess this is how vim knows which chunk you are targeting (when there are multiple conflicted chunks), then run

```
:diffg RE  " get from REMOTE
:diffg BA  " get from BASE
:diffg LO  " get from LOCAL
```
 as needed



------