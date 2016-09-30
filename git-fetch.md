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

i.e.
