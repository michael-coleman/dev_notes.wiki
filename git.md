[Back to home](Home)

git - overview
================

this page serves two purposes

1. Provides an index for specific commands / info
2. provides links/pointers to how to's for tasks where it is not obvious which command you should even
be using!

---------------------------------------------------------------

Git concepts and definitions
-----------------------------

* [Git concepts and definitions](git-concepts-definitions)
    * git tree
    * Working Tree

-------------------------------------------------------------------------------

Bare repositories
-----------------

* [bare repos](git-bare-repositories)


-------------------------------------------------------------------------------

reflog / refspec
----------------

It seems the reflog controls what branches are pull (and pushed?) to when  
`git push REMOTE BRANCH` is run, according to [git book](https://git-scm.com/book/en/v2/Git-Internals-The-Refspec)


> If you want Git instead to pull down only the master branch each time, and not every other branch on the remote server, you can change the fetch line from something like

    fetch = +refs/heads/*:refs/remotes/origin/*

 to

    fetch = +refs/heads/master:refs/remotes/origin/master 

* <https://git-scm.com/book/en/v2/Git-Internals-The-Refspec>

---------------------------------------------------------------

`git branch`
------------

* [git branching](git-branching)
    * Show remote branch tracking status
    * pushing branches to remotes (+ adding tracking)
    * fixing commits to the wrong branch

---------------------------------------------------------------

`git diff` 
----------

* [diff](git-diff) 
    * using `vimdiff` for diffing


-----------------------------------

`git difftool`
----------------

* [git difftool](git-difftool.md)

#### Also includes - **non-obvious items**

* [how-to-preview-the-changes-a-merge-would-make](https://github.com/michael-coleman/dev_notes/wiki/git-difftool.md#how-to-preview-the-changes-a-merge-would-make-using-difftool)

-------------------------------------------------------------------------

`git ls-remote`
---------------

#### Show branches on remotes 
(i.e. what branches could/would I get if I fetched)

    git ls-remote --heads <remote-name>



-----------------------------------------------------------------

`git merge`
-----------

* [merging](git-merging)
    * using `vimdiff` as git mergetool
    * resolving merge conflicts

----------------------------

`git push`
--------

* [git push](git-push.md)

#### Includes

* **How to set tracking options on a branch** - <https://github.com/michael-coleman/dev_notes/wiki/git-push.md#set-tracking-options>

-------------------------------------------------------------------------------

`git remote`
-------------
* [git-remotes](git-remotes)
    * setting up remote on local filesystem

#### Includes - non obvious items

* [Showing status/overview's for local and remote branches](https://github.com/michael-coleman/dev_notes/wiki/git-remotes#showing-statusoverviews-for-local-and-remote-branches)



-----------------------------------------------------------------------------------------

how to's for tasks where it is not obvious which command you should even be using!
-----------------------------------------------------------------------------------

### Add tracking between the remote and local branches

there are two commands which you can use to achieve this `git push` or `git branch`.   

------

this seems to work after I initially pushed a branch using `git push remote new_branch` - which didnt track properly
```
git push --set-upstream origin <new_branch>
```
#### Explanation

It seems this command sets the remote branch as "tracked" as a "side effect"/extra command during a push. per this SO answer - <http://stackoverflow.com/a/12694311/4668401>

------

The git-scm.com/book actually covers it pretty well - <http://git-scm.com/book/en/v2/Git-Branching-Remote-Branches#Tracking-Branches>

from the git-scm.com/book

> [if you] want to change the upstream branch you’re tracking, you can use the 
> `-u` or `--set-upstream-to`  option to `git branch` to explicitly set it at any time.

```
$ git branch -u origin/serverfix
Branch serverfix set up to track remote branch serverfix from origin.
```
tested and it works! e.g.
```
ubuntu@ubuntu:/tmp/mikes/test_branches$ git branch --set-upstream-to milkshake/test_remote_branch_tracking 
Branch test_remote_branch_tracking set up to track remote branch test_remote_branch_tracking from milkshake.
ubuntu@ubuntu:/tmp/mikes/test_branches$ git branch -vv
  another                     4bdd5f1 added --conflictiung-- text on line 1
  master                      4bdd5f1 added --conflictiung-- text on line 1
* test_remote_branch_tracking 9638b94 [milkshake/test_remote_branch_tracking: ahead 1] will this cause git to report ahead/behind details
ubuntu@ubuntu:/tmp/mikes/test_branches$ gits
On branch test_remote_branch_tracking
Your branch is ahead of 'milkshake/test_remote_branch_tracking' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working directory clean

```

### "other" answers / resources

* The supposedly canonical SO post - <http://stackoverflow.com/questions/520650/make-an-existing-git-branch-track-a-remote-branch>
* I also asked this question on SO - <http://stackoverflow.com/questions/31089059/how-do-i-get-a-new-git-branch-to-show-its-state-relative-to-its-remote/31089325#31089325>