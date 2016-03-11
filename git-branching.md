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

## Add tracking between the remote and local branches

there are two commands which you can use to achieve this git **PUSH** or git **BRANCH**.   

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


------

## Git commit to wrong branch fix

* <https://gist.github.com/adomasbc/95b3d049dd9884cc1b8b> 
