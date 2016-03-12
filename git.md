[Back to home](Home)

git - overview
================

this page serves two purposes

1. Provides an index for specific commands / info
2. provides links/pointers to how to's for tasks where it is not obvious which command you should even
be using!

-------------------------------------------------------------------------------

Bare repositories
-----------------

* [bare repos](git-bare-repositories)

------------------------------------------------------------------------------

Git concepts and definitions
-----------------------------

* [Git concepts and definitions](git-concepts-definitions)
    * git tree
    * Working Tree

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
    * [create a local branch based on a remote tracking branch](https://github.com/michael-coleman/dev_notes/wiki/git-branching#create-a-local-version-of-remote-tracking-branch)
    * [List out your branches - LOCAL and REMOTE](https://github.com/michael-coleman/dev_notes/wiki/git-branching#list-out-all-branches-the-repo-has---local-and-remote-etc)

#### Add tracking between a local and remote branch - using `git branch`

* [Add tracking between a local and remote branch](https://github.com/michael-coleman/dev_notes/wiki/git-branching#adding-tracking-between-a-local-and-remote-branch)

---------------------------------------------------------------

`git diff` 
----------

* [diff](git-diff) 
    * using `vimdiff` for diffing


-----------------------------------

`git difftool`
----------------

* [git difftool](git-difftool.md)

### how-to-preview-the-changes-a-merge-would-make

* [how-to-preview-the-changes-a-merge-would-make](https://github.com/michael-coleman/dev_notes/wiki/git-difftool.md#how-to-preview-the-changes-a-merge-would-make-using-difftool)

-------------------------------------------------------------------------

`git fetch`
-----------

* [git fetch](git-fetch)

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
----------

* [git push](git-push.md)

#### How to add tracking between a local and a remote branch - using `git push`

* [How to add tracking between a local and a remote branch](https://github.com/michael-coleman/dev_notes/wiki/git-push.md#add-tracking-between-the-remote-and-local-branches)

-------------------------------------------------------------------------------

`git remote`
-------------
* [git-remotes](git-remotes)
    * setting up remote on local filesystem

#### Showing status/overview's for local and remote branches

* [Showing status/overview's for local and remote branches](https://github.com/michael-coleman/dev_notes/wiki/git-remotes#showing-statusoverviews-for-local-and-remote-branches)


-------------------------------------------------------------------------------

git miscellaneous
-----------------

Git commit to wrong branch fix
------------------------------

* <https://gist.github.com/adomasbc/95b3d049dd9884cc1b8b> 