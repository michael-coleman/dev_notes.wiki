[Back to home](Home) | [Back to git](git)

# Git branching

------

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

Note: `--track` option is enabled by default for remote branches and you can omit it.  
From `man git branch`

> git branch [--set-upstream | --track | --no-track] [-l] [-f] <branchname> [<start-point>]  
> ...  
> The command’s second form creates a new branch head named <branchname> which points to the current HEAD, or <start-point> if given.  


Alternative commands

* `git checkout -b name origin/<remote` - Create branch and checkout at the same time
* `git checkout <remote_tracking_branch_name>` - [explanation](http://stackoverflow.com/a/34036978/4668401)  

I asked a question on stackoverflow which explains this alot - <http://stackoverflow.com/questions/34036421/how-can-i-checkout-to-a-remote-tracking-branch-in-git>  

.  



#### **Important: read this**

`git branch -vv` will **NOT** tell you or give any useful information when there are *no* remote branches being tracked! It only displays info **if a branch is being tracked**. So in other words if you get a meaningless commit message back from the command - this *is* how you tell that there are no remotes being tracked!  
Also as of `git 1.8.3` you can get the tracked upstream branch highlighted in blue if you set the color.ui config value to always, i.e.
```
git config color.ui always
```

* Source - <http://stackoverflow.com/a/16162827/6309>

see [git-scm book docs for more details](http://git-scm.com/book/en/v2/Git-Branching-Remote-Branches)

------



------

## Git commit to wrong branch fix

* <https://gist.github.com/adomasbc/95b3d049dd9884cc1b8b> 
