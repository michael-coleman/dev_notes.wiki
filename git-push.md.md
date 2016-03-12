[Back to Home](Home) | [Back to git](git)

git push
=========

pushing to a remote for the first time
--------------------------------------

When you push a newly created local branch the remote branch wont exist.  
This is even the case for the `master` branch ,e.g. if you ran `git branch` (to list out 
the branches) inside an initialised `--bare` repo you will get nothing.  
Therefore when pushing these new branches the following needs to be done 

* **checkout** to the branch you want `push`'ed to remote
* **Create** the new remote branch and **assign a name** to it
* **push the commits** of the local branch to this new remote branch
* set any **tracking options** on it


### Create and name the new remote branch and send commits

and also 

### push an existing branch - the same command is used for both situations!

i.e. there is no *"create a branch on the remote"* command when pushing a branch to a remote for the first time, you use the same command as you could use for an already established remote branch,

    git push [--set-upstream] REMOTE BRANCH

git will automatically detect if the branch on the remote doesn't exist and it will create and name the branch.  e.g. 


    ubuntu@ubuntu:/tmp/mikes/test_branches$ git push milkshake test_remote_branch_tracking 
    ...
    To /home/ubuntu/milkshake/
    * [new branch]      test_remote_branch_tracking -> test_remote_branch_tracking

#### How can I reason about this `git push REMOTE BRANCH` command?

git-scm.com/book has pretty good explanation - <http://git-scm.com/book/en/v2/Git-Branching-Remote-Branches#Pushing>, i.e. `git push REMOTE BRANCH_NAME_AS_IT_EXISTS_ON_REMOTE` (basically) says,

> “Take my local branch (that I am currently checked out on) and push it to update the remote’s **BRANCH_NAME_AS_IT_EXISTS_ON_REMOTE** branch.”


### Add tracking between the remote and local branches

Note: apparently you can also use [git branch](git-branching) to set tracking options - presumably without the push

It seems this command sets the remote branch as "tracked" as a "side effect"/extra command during a push. per this SO answer - <http://stackoverflow.com/a/12694311/4668401>

    git push --set-upstream origin <new_branch>
   

------


```
git push --set-upstream origin <new_branch>
```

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

--------------------------------------------------------------------------------

git behaviour regarding physical files vs. data/diff objects
------------------------------------------------------------

When you push the branch it doesnt seem to create working copies of the files on the remote - but IT DOES provide the git objects/blobs from which files can be created  (not sure about binaries though) 
From my experiments using a `--bare`  local repo, when you push a branch (to a `--bare` repo) that repo will initially **not contain the working directory** - if you were to clone the `--bare` repo into a third repo - that third repo also  - would **not contain the working directory files** (because you cloned from a bare repo?), but if you then ran `git merge <repo_that_you_pushed_branch_to> master` within the third repo, then **you would get the files you were after**.  



Note If you use `git remote show origin ` after first pushing a branch to a remote (without using any explicit `--set-upstream-to` option ) it seems that the upstream tracking is added automatically? however this **is not the case**. If you dont explicitly set the upstream - when you add commits locally, git wont tell you that you are ahead of the remote.  
e.g. here is output of new repo containing a couple of commits - when simply `git push origin master` was used.
```
$ git remote show origin 
* remote origin
  Fetch URL: git@bitbucket.org:MichaelColeman/quote-now-v4.git
  Push  URL: git@bitbucket.org:MichaelColeman/quote-now-v4.git
  HEAD branch: master
  Remote branch:
    master tracked
  Local ref configured for 'git push':
    master pushes to master (fast-forwardable)
```
And git would not give notifications when your local commits would get ahead of remote, after running git 
```
branch --set-upstream-to origin/master 
```
you get 
```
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

```
and now git reports when your local commits get ahead of remote

```
git branch -vv
```