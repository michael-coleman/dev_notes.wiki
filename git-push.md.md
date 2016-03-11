[Back to Home](Home.md) | [Back to git](git.md)

git push
=========

`git push` basic usage
--------------------

push a local branch to a remote (i.e. push the physical data "snapshot" objects to remote)

* **Create the branch and checkout to it** - The branch you are checked out matters.  The branch you are currently on sets the context for commands, similar to `current working directory` for a shell and windows/panes in tmux.  
e.g. `git push` assumes the branch you are currently checked out on, is the one you want to push. similar to how you need to be checked out to target branch when merging. 
* **Add any local commits**
* **Push the branch to the remote for the first time**  

    git push <remote_name> <branch_name>


### `push`'ing to a remote for the first time
When you push a newly created local branch the remote branch wont exist.  
This is even the case for the `master` branch ,e.g. if you ran `git branch` (to list out 
the branches) inside an initialised `--bare` repo you will get nothing.  
Therefore when pushing these new branches you have 

* assign a name to the new remote branch
* push the commits of the local branch to this new remote branch
* set any tracking options on it

 `git push <remote> <branch>` note:  this will create the local branch on the remote, if it didn't already exist.  
as opposed to the normal `git push` you normally do when pushing a tracked branch




* **git-scm.com/book/** has pretty good explanation - <http://git-scm.com/book/en/v2/Git-Branching-Remote-Branches#Pushing>

from the git-scm.com/book , the command `git push <remote_name> <branch_name>` (basically) says, 

> “Take my serverfix local branch (that I am currently checked out on) and push it to update the remote’s serverfix branch.”

Even though I tend to associate the command `git push` with pushing changes to an existing remote branch - it seems when you run it initially - it will create it on the remote, if it doesnt already exist.  
i.e. you dont have to explicitly run a *"create a branch on the remote"* command  
e.g. git gives this output:
```
ubuntu@ubuntu:/tmp/mikes/test_branches$ git push milkshake test_remote_branch_tracking 
...
To /home/ubuntu/milkshake/
 * [new branch]      test_remote_branch_tracking -> test_remote_branch_tracking

```


#### Physical files + object data (from which physical files can be created)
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