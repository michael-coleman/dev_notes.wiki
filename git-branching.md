[Back to home](Home) | [Back to git](git)

`git branch`
============

Note: it seems `git branch` command uses a "/" between `<remote>` and `<branch>`, `git push` uses a space.

-----------------------------------------------------------------------------

List out all branches the repo has - local and remote etc
-----------------------------------------------------

    git branch -avv

* for more info try: `git branch -h`

-----------------------------------------------------------------------------
Create a local version of remote tracking branch
------------------------------------------------

Create a local branch based on remote tracking branch (that you probably fetched using `git fetch <remote> <branch>`).  

    git branch --track branch-name origin/branch-name

Note: `--track` option is enabled by default for remote branches and you can omit it.  
From `man git branch`

> git branch [--set-upstream | --track | --no-track] [-l] [-f] <branchname> [<start-point>]  
> ...  
> The command’s second form creates a new branch head named <branchname> which points to the current HEAD, or <start-point> if given.  


Alternative commands

* `git checkout -b name REMOTE/REMOTE_TRACKING_BRANCHNAME` - Create branch and checkout at the same time
* `git checkout REMOTE_TRACKING_BRANCHNAME` - [explanation](http://stackoverflow.com/a/34036978/4668401)  

I asked a question on stackoverflow which explains this alot - <http://stackoverflow.com/questions/34036421/how-can-i-checkout-to-a-remote-tracking-branch-in-git>  

### git book info on fetching remote branches then creating local copies

from:  
https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches#dont-type-your-password-every-time-MYUQhpSOIx

> It’s important to note that when you do a fetch that brings down new remote-tracking branches, you don’t automatically have local, editable copies of them. In other words, in this case, you don’t have a new serverfix branch – you only have an origin/serverfix pointer that you can’t modify.

NOTE: that Scott Chacon seems to call the local read only reference branches:  
*remote-tracking branches*  

#### also see video on this

Git\ Tutorial\ -\ Remotes-Tracking\ remote\ branches-I1U6ZWjAuyo.mp4


-------------------------------------------------------------------------------------------
What is tracking?
-----------------
tracking may or may not be the same thing as "upstream information"

What has worked with testing is that tracking means

1. ahead/behind information is reported by commands like 
    * `git status` or
    * `git branch -vv`
2. the simple `git push` command works,  
i.e. if you are checked out on the local tracked branch and run `git push` with no `<remote> <remote_branch>` specified, git automatically assumes you meant to push to the tracked remote branch and fulfils the push, otherwise it errors with `fatal: No configured push destination.`

### Proof/testing

#### prior to setting tracking

**no ahead behind info**  

    % git branch -vv
    * master 4fecb1c Merge remote-tracking branch 'gh_dev_notes/master'

also when you run `git push|pull` git doesnt know which branch you want it to send the commits to

    % git push|pull
    fatal: No configured push destination.
    Either specify the URL from the command-line or configure a remote repository using
    ...

### Once a local branch tracks a remote branch 
e.g. after I run

    % git branch -u gh_dev_notes/master
    Branch master set up to track remote branch master from gh_dev_notes.

**now git reports ahead behind info**  

    % git branch -vv
    * master 4fecb1c [gh_dev_notes/master: ahead 2] Merge remote-tracking branch 'gh_dev_notes/master'

#### Git maps `git push|pull` to the remote?? 
does it - it seems like more of a default "remote" thing than a default branch**  
I think whether or not the plain `git pull | push` commands will automatically 
a specific remote will probably be a combination **what branch branch you are checked  
out to, and what remote that belongs to, as well as whether it has a remote tracking  
branch**.  
   
    % git push|pull
    Username for 'https://github.com'
    ...

### does tracking also mean?

* When branches are tracking deleting the local one and pushing the deletion to remote will delete the remote branch as well?

--------------------------------------------------------------------------------------------
How can I tell which branches are tracking and which are not?
------------------------------------------------------------
note: this is pretty messed up, but its the best answer I know of 

    git branch -vv

#### Result if no branches being tracked
if you get a totally meaningless commit message back from the command - this *is* how you tell that there are no remotes branches being tracked!

    % git branch -vv
    * master 4fecb1c Merge remote-tracking branch 'gh_dev_notes/master'

#### Result if a branch is being tracked

    % git branch -vv
    * master 3965c10 [origin/master] started a script 'cheat'
                      ^^^^^^^^^^^^^ these brackets and [origin/master] in blue means its "tracking"
                                    BUT colors may need to be setup - see notes on config below

If the branch is ahead/behind the remote then - I believe - you will actually get a more meaningful indicator that its tracked.  
Also as of `git 1.8.3` you can get the tracked upstream branch highlighted in blue if you set the color.ui config value to always, i.e.

    git config color.ui always

* Source - <http://stackoverflow.com/a/16162827/6309>

see [git-scm book docs for more details]
(http://git-scm.com/book/en/v2/Git-Branching-Remote-Branches)

---------------------------------------------------------------------------
Adding tracking between a local and remote branch
-------------------------------------------------

Quick answer, **checkout to the local branch you want to set tracking to**, then use:

    git branch --set
                    ^ you can use <Tab> here 

using zsh completion in this way, zsh  will complete the option AND the option  
argument to:

    git branch --set-upstream-to=origin/master

Note: As per usual git considers the branch you are checked out on to be the local branch "implied argument" and you pass the remote branch as an argument to `git branch` 

    git branch [--set-upstream | --track | --no-track] [-l] [-f] <branchname> [<start-point>]
    or
    git branch (--set-upstream-to=<upstream> | -u <upstream>) [<branchname>]

`man git branch` explains the difference between 

* `[--set-upstream | --track | --no-track]`
* and 
* `(--set-upstream-to=<upstream> | -u <upstream>)`.  

Also, from the [git-scm.com/book](http://git-scm.com/book/en/v2/Git-Branching-Remote-Branches#Tracking-Branches)

> If you already have a local branch and want to set it to a remote branch you just pulled down, or want to change the upstream branch you’re tracking, you can use the 
> `-u` or `--set-upstream-to`  option to `git branch` to explicitly set it at any time.


    $ git branch -u origin/serverfix
    Branch serverfix set up to track remote branch serverfix from origin.

tested and it works! e.g.

    ubuntu@ubuntu:/tmp/mikes/test_branches$ git branch --set-upstream-to milkshake/test_remote_branch_tracking 
    Branch test_remote_branch_tracking set up to track remote branch test_remote_branch_tracking from milkshake.
    ubuntu@ubuntu:/tmp/mikes/test_branches$ git branch -vv
     another                     4bdd5f1 added --conflictiung-- text on line 1
     master                      4bdd5f1 added --conflictiung-- text on line 1
    * test_remote_branch_tracking 9638b94 [milkshake/test_remote_branch_tracking: ahead 1] will this cause git
      to report ahead/behind details
    ubuntu@ubuntu:/tmp/mikes/test_branches$ gits
    On branch test_remote_branch_tracking
    Your branch is ahead of 'milkshake/test_remote_branch_tracking' by 1 commit.
    ...

from `man git branch`  

> If no BRANCH_NAME is specified, then it defaults to the current branch.


### "other" answers / resources

* The supposedly canonical SO post - <http://stackoverflow.com/questions/520650/make-an-existing-git-branch-track-a-remote-branch>
* I also asked this question on SO - <http://stackoverflow.com/questions/31089059/how-do-i-get-a-new-git-branch-to-show-its-state-relative-to-its-remote/31089325#31089325>

---------------------------------------------------------------------------------------

### Unset upstream 

1. checkout to the branch you want to unset (remove tracking info for)
2. run command: `git branch --unset-upstream`