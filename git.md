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

`git branch`
------------

* [git branching](git-branching)
    * Show remote branch tracking status
    * pushing branches to remotes (+ adding tracking)
    * [create a local branch based on a remote tracking branch](https://github.com/michael-coleman/dev_notes/wiki/git-branching#create-a-local-version-of-remote-tracking-branch)
    * [List out your branches - LOCAL and REMOTE](https://github.com/michael-coleman/dev_notes/wiki/git-branching#list-out-all-branches-the-repo-has---local-and-remote-etc)

#### Add tracking between a local and remote branch - using `git branch`

* [Add tracking between a local and remote branch](https://github.com/michael-coleman/dev_notes/wiki/git-branching#adding-tracking-between-a-local-and-remote-branch)

also in this page:

* fetch remote branch and tags (refs) to create local read-only references
to remote branches
* create local editable copies of those remote reference branches

---------------------------------------------------------------

Git concepts and definitions
-----------------------------

* [Git concepts and definitions](git-concepts-definitions)
    * git tree
    * Working Tree
    * [reflog / refspec](https://github.com/michael-coleman/dev_notes/wiki/git-concepts-definitions#reflog--refspec)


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


--------------------------------------------------------------------------------

`git push`
----------

* [git push](git-push.md)

#### How to add tracking between a local and a remote branch - using `git push`

* [How to add tracking between a local and a remote branch](https://github.com/michael-coleman/dev_notes/wiki/git-push.md#add-tracking-between-the-remote-and-local-branches)

#### How to tell if a branch is tracking a remote - using `git remote show origin`
**note: this method sucks - its unbelievably confusing!** - its only documented here so 
you know to watch out for its use in the wild or other people suggesting it.
* How to tell if a branch is tracking is explained as part of [git-behaviour-regarding-physical-files-vs-datadiff-objects](https://github.com/michael-coleman/dev_notes/wiki/git-push.md#git-behaviour-regarding-physical-files-vs-datadiff-objects)

#### git-behaviour-regarding-physical-files-vs-datadiff-objects

* [git-behaviour-regarding-physical-files-vs-datadiff-objects](https://github.com/michael-coleman/dev_notes/wiki/git-push.md#git-behaviour-regarding-physical-files-vs-datadiff-objects)

----------------------------------------------------------------------------------
Rebasing
-----------

* [simple example of git rebase]
(https://www.derekgourlay.com/blog/git-when-to-merge-vs-when-to-rebase/) 
* [git book - rebase]
(https://git-scm.com/book/en/v2/Git-Branching-Rebasing)

Note: it seems rebasing can be achieved, by 

    git pull --rebase

or there is an actual command dedicated to this:

    git rebase

-------------------------------------------------------------------------------

`git remote`
-------------
* [git-remotes](git-remotes)
    * setting up remote on local filesystem

#### Showing status/overview's for local and remote branches

* [Showing status/overview's for local and remote branches](https://github.com/michael-coleman/dev_notes/wiki/git-remotes#showing-statusoverviews-for-local-and-remote-branches)


-------------------------------------------------------------------------------
miscellaneous
-----------------

* [Git commit to wrong branch fix](https://gist.github.com/adomasbc/95b3d049dd9884cc1b8b)

### Pull new updates from original GitHub repository into forked GitHub repository

* http://stackoverflow.com/questions/3903817/pull-new-updates-from-original-github-repository-into-forked-github-repository/3903835#3903835
* http://stackoverflow.com/questions/39483034/maintaining-a-branch-that-syncing-with-upstream#39483565
* This re-covers the basics of the `git rebase` operation itself  
https://git-scm.com/book/en/v2/Git-Branching-Rebasing

### Writing good commit messages

* http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html
* http://chris.beams.io/posts/git-commit/