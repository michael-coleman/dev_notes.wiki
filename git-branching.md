[Back to home](Home.md) | [Back to git](git.md)

## Git branching

******

### How to create a new branch, push it to a remote + add tracking between the remote and local

this seems to work after I initially pushed a branch using `git push remote new_branch` - which didnt track properly
```
git push --set-upstream origin new_branch
```


******

### Tracking

to report out what the state of tracking is between local and remote branches

```
git remote show (remote)
```