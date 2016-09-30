[Back to home](Home) | [Back to git](git)

`git fetch`
===========


Fetch all remote branches
-------------------------

Note: if `git fetch` is used without specifying remote *git assumes origin*

    git fetch <remote>

### Fetch specific branch from remote

    git fetch <remote> <branch>

------------------------------------------------------------------------------------
Relationship between `git fetch`, refspec and remote tracking branches
----------------------------------------------------------------------

If I run this command

    git fetch upstream +refs/heads/master:refs/remotes/upstream/woozle_wozzle
                                    ^     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                    |      This becomes the `ref` for the remote
                                    |      tracking branch, based on this remote
                                    `---- branch

i.e. a new **remote tracking** branch will be created, if there wasn't a `.....::refs/remotes/upstream/woozle_wozzle`
already, i.e.

    % git fetch upstream +refs/heads/master:refs/remotes/upstream/woozle_wozzle
    From https://github.com/tmux-plugins/tmux-continuum
     * [new branch]      master     -> upstream/woozle_wozzle
    %
    % git branch -avv
    * test_master                    499b6a7 [upstream/master] Merge pull re.....
     remotes/upstream/master        499b6a7 Merge pull re....
     remotes/upstream/woozle_wozzle 499b6a7 Merge pull re.......

and also

```
% tree .git/refs                                                            test_master:test_git_fetch_workflow/.
.git/refs
├── heads
│   └── test_master
├── remotes
│   └── upstream
│       ├── master
│       └── woozle_wozzle
└── tags
    ├── v1.0.0
    ├── v2.0.0
```
