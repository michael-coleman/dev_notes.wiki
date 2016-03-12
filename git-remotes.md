[Back to home](Home) | [Back to git](git)

`git remote`
========


Listing remotes
---------------


    git remote [-vv]

---------------------------------------------------------------------------------

Showing status/overview's for local and remote branches
-------------------------------------------------------


    git remote show <remote_name>

### Show branches on remotes (i.e. what branches could/would I get if I fetched)

    git ls-remote --heads <remote-name>




------

## adding a remote

```
git remote add <remote_name> <path_to_remote>
```

where path to remote could be:

* a full path name for another repo on the same filesystem/OS
* a URL to git repo - using SSH or HTTPS

------

## Setting up remote on local filesystem

* see michaelmarner git tut's - Ep. 3 part 2 

steps

* Create folder to house local repo, and `cd` into it
* run `git init --bare`
* add remote as normal - passing **file path - instead of URL**, i.e.  
could use

    git remote add <remote_name> <URL_to_remote>
or
    git remote add <remote_name> <file_path_to_remote>

Note: whilst you can create a reference to a remote repo location in your local repo, that remote must be a initialised git repo - in order to be able to communicate with it (and you will need to have write access).  
If the repo is not estalished in the remote location you will get errors, e.g.

> ubuntu@ubuntu:/tmp/mikes/test_branches$ git push test master  
> fatal: '/home/ubuntu/test_remote/' does not appear to be a git repository  
> fatal: Could not read from remote repository.  
>  
> Please make sure you have the correct access rights and the repository exists.

