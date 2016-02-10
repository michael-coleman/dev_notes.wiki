[Back to home](Home.md) | [Back to git](git.md)

# Git branching

******

Note: Interestingly, it seems `git branch` command uses a "/" between `<remote>` and `<branch>`, push uses a space.

------

## Branching basics


### Create a branch and checkout to it


    git checkout -b new_branch


------

## **Showing status/overview's for local and remote branches **


### Get remote status/overview

    git remote show <remote_name>

### Show branches on remotes (i.e. what branches could/would I get if I fetched)

    git ls-remote --heads <remote-name>

### List out the branches you have locally (including remote tracking branches you have fetched)

    git branch -a

* for more info try: `git branch -h`

------

## **Interacting with remote branches**

## Fetching and Merging from remotes

### Fetch all remote branches

Note: if `git fetch` is used without specifying remote *git assumes origin*

    git fetch <remote>

### Fetch specific branch from remote

    git fetch <remote> <branch>

### Create a local version of remote tracking branch 
(that you probably fetched using `git fetch <remote> <branch>`).  
.  
Create a local branch based on remote tracking branch

    git branch --track branch-name origin/branch-name

Note: --track option is enabled by default for remote branches and you can omit it.  
From `man git branch`

> git branch [--set-upstream | --track | --no-track] [-l] [-f] <branchname> [<start-point>]  
> ...  
> The command’s second form creates a new branch head named <branchname> which points to the current HEAD, or <start-point> if given.  

Note: --track option is enabled by default for remote branches and you can omit it.  

Alternative commands

* `git checkout -b name origin/<remote` - Create branch and checkout at the same time
* `git checkout <remote_tracking_branch_name>` - [explanation](http://stackoverflow.com/a/34036978/4668401)  

I asked a question on stackoverflow which explains this alot - <http://stackoverflow.com/questions/34036421/how-can-i-checkout-to-a-remote-tracking-branch-in-git>  

.  


## Pushing to a remote
### push a local branch to a remote (i.e. push the physical data "snapshot" objects to remote)

* **Create the branch and checkout to it** - The branch you are checked out matters.  The branch you are currently on sets the context for commands, similar to `current working directory` for a shell and windows/panes in tmux.  
e.g. `git push` assumes the branch you are currently checked out on, is the one you want to push. similar to how you need to be checked out to target branch when merging. 
* **Add any local commits**
* **Push the branch to the remote for the first time**  
Note: when you do it the first time - the remote branch wont exist (not even master)  
e.g. if you ran `git branch`- inside an initialised `--bare` repo you will get nothing  
so you will have to specify the complete name for the `remote + branch` - which I believe will create the local branch on the remote.  
as opposed to the normal `git push` you normally do when pushing a tracked branch

```
git push <remote_name> <branch_name>
```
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
#### **Important: read this**

`git branch -vv` will **NOT** tell you or give any useful information when there are *no* remote branches being tracked! It only displays info **if a branch is being tracked**. So in other words if you get a meaningless commit message back from the command - this *is* how you tell that there are no remotes being tracked!  
Also as of `git 1.8.3` you can get the tracked upstream branch highlighted in blue if you set the color.ui config value to always, i.e.
```
git config color.ui always
```

* Source - <http://stackoverflow.com/a/16162827/6309>

see [git-scm book docs for more details](http://git-scm.com/book/en/v2/Git-Branching-Remote-Branches)

******

## Add tracking between the remote and local branches

there are two commands which you can use to achieve this git **PUSH** or git **BRANCH**.   

******

this seems to work after I initially pushed a branch using `git push remote new_branch` - which didnt track properly
```
git push --set-upstream origin <new_branch>
```
#### Explanation

It seems this command sets the remote branch as "tracked" as a "side effect"/extra command during a push. per this SO answer - <http://stackoverflow.com/a/12694311/4668401>

******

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


******

## Git commit to wrong branch fix

* <https://gist.github.com/adomasbc/95b3d049dd9884cc1b8b> 