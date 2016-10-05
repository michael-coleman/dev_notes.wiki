[Back to Home](Home) | [Back to git](git)

git push
=========

pushing to a remote for the first time
--------------------------------------

When you push a newly created local branch the remote branch wont exist.  
This is even the case for the `master` branch ,e.g. if you ran `git branch` (to list out 
the branches) inside an initialised `--bare` repo you will get nothing.  
(and github and bitbucket repo's are `--bare` style).
Therefore when pushing these new branches the following needs to be done 

* **checkout** to the branch you want `push`'ed to remote
* **Create** the new remote branch and **assign a name** to it
* **push the commits** of the local branch to this new remote branch
* set any **tracking options** on it


#### Command to create and name the new remote branch is the exact same command to push data to an existing branch!

i.e. there is no *"create a branch on the remote"* command when pushing a branch to a remote for the first time, you use the same command as you could use for an already established remote branch,

    git push [--set-upstream | --track | -u] REMOTE BRANCH

git will automatically detect if the branch on the remote doesn't exist and it will create and name the branch.  e.g. 

    ubuntu@ubuntu:/tmp/mikes/test_branches$ git push milkshake test_remote_branch_tracking 
    ...
    To /home/ubuntu/milkshake/
    * [new branch]      test_remote_branch_tracking -> test_remote_branch_tracking

**Note:** it seems `git branch` command uses a "/" between `<remote>` and `<branch>`, `git push` uses a space.

#### How can I reason about this `git push REMOTE BRANCH` command?

git-scm.com/book has pretty good explanation - <http://git-scm.com/book/en/v2/Git-Branching-Remote-Branches#Pushing>, i.e. `git push REMOTE BRANCH_NAME_AS_IT_EXISTS_ON_REMOTE` (basically) says,

> “Take my local branch (that I am currently checked out on) and push it to update the remote’s **BRANCH_NAME_AS_IT_EXISTS_ON_REMOTE** branch.”

### Does pushing a branch for the first time automatically add tracking?

No.  
If you use `git remote show origin ` after first pushing a branch to a remote (without using any explicit `--set-upstream-to` option ) it seems that the upstream tracking is added automatically? however this **is not the case**.  
This is mostly due to the stupidly ambiguous output of `git remote show origin `, but if you don't explicitly set the upstream - when you add commits locally, git wont tell you that you are ahead of the remote.  
e.g. here is output of new repo containing a couple of commits - when simply  
`git push origin master` was used.

    $ git remote show origin 
    * remote origin
      Fetch URL: git@bitbucket.org:MichaelColeman/quote-now-v4.git
      Push  URL: git@bitbucket.org:MichaelColeman/quote-now-v4.git
      HEAD branch: master
      Remote branch:
        master tracked
      Local ref configured for 'git push':
        master pushes to master (fast-forwardable)

And git would not give notifications when commits on your local branch was ahead/behind its remote, after running 

    git branch [--set-upstream-to | -u] origin/master  

you get 

    $ git remote show origin
    * remote origin
      Fetch URL: git@bitbucket.org:MichaelColeman/quote-now-v4.git
      Push  URL: git@bitbucket.org:MichaelColeman/quote-now-v4.git
      HEAD branch: master
      Remote branch:
        master tracked
    --------------------------------------------
      Local branch configured for 'git pull':
        master merges with remote master            This bit isn't there without --set-upstream 
    --------------------------------------------------------------------------------------------
      Local ref configured for 'git push':
        master pushes to master (fast-forwardable)


and now git reports the commits on your local branch relative to its remote tracking branch

-------------------------------------------------------------------------------------------
What is tracking?
-----------------

see [what is branch "tracking"](https://github.com/michael-coleman/dev_notes/wiki/git-branching#what-is-tracking)


-------------------------------------------------------------------------------------------

#### Add tracking between the remote and local branches using `git push`
Just in the same way the same command `git push` is used, both to make a new remote branch and to push new data to an existing one, its also the same command modify the tracking status, i.e.

    git push [-u | --track | --set-upstream] origin <new_branch>

It seems this command sets the remote branch as "tracked" as a "side effect"/extra command during a push. per this SO answer - <http://stackoverflow.com/a/12694311/4668401>   
Note: apparently you can also use [git branch](git-branching) to set tracking options - presumably without the push i.e. `git branch -u origin/serverfix`

--------------------------------------------------------------------------------

`git push` behaviour regarding physical files vs. data/diff objects
-------------------------------------------------------------------

When you push the branch it doesn't seem to create working copies of the files on the remote - but IT DOES provide the git objects/blobs from which files can be created.  
From my experiments using a `--bare`  local repo, when you push a branch (to a `--bare` repo) that repo will initially **not contain the working directory** - no surprises there [that-is-the-point-of-bare-repos](https://github.com/michael-coleman/dev_notes/wiki/git-bare-repositories#what-is-the-point-of-bare-repos)  
If you were to clone the `--bare` repo into a third repo - that third repo also  - would **not contain the working directory files** (because you cloned from a bare repo?), but if you then ran `git merge <repo_that_you_pushed_branch_to> master` within the third repo, then **you would get the files you were after** (because `git merge` involves checking in commits to branch, updating HEAD, then checking out those commits to working directory?).  

--------------------------------------------------------------------------------
git push - using refspecs 
-----------------------------
### NOTE: this also contains info on how to delete a remote branch using refspecs

* https://git-scm.com/book/en/v2/Git-Internals-The-Refspec#Pushing-Refspecs
