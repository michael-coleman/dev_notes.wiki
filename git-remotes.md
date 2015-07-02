[Back to home](Home.md) | [Back to git](git.md)

# remotes

******

## Listing remotes

```
git remote [-vv]
```

details/more info on remote
```
git remote show <remote_name>
```

******

## adding a remote

```
git remote add <remote_name> <path_to_remote>
```

where path to remote could be:

* a full path name for another repo on the same filesystem/OS
* a URL to git repo - using SSH or HTTPS

******

## Setting up remote on local filesystem

* see michaelmarner git tut's - Ep. 3 part 2 

steps

* Create folder to house local repo, and `cd` into it
* run `git init --bare`
* add remote as normal - passing **file path - instead of URL**, i.e.  
`git remote add <remote_name> <path_to_remote>`
