[back to home](Home) | [back to git](git)

# git diff

------

## Interpreting diff output

* How to read a diff - general concepts - <http://www.git-tower.com/learn/git/ebook/command-line/advanced-topics/diffs>
* Interpreting chunk headers (i.e. the `@@ -1,4 +1,5 @@` parts) -  
** Note I suspect the reason the numbers dont always add up properly is because the changeset will have typically have caused the number of lines to have changed!!** - <http://stackoverflow.com/a/8558896>

------

## Diffing between branches

to get a "overview" type diff - showing the files and `A`, `M`, & `D` prefixes
```
git diff --name-status branch1..branch2
```

* source - <http://blog.firsthand.ca/2011/05/compare-git-branches-compare-two-files.html>

#### ordering of branches being diff'ed

It seems that the command
```
git diff --name-status branch1..branch2
```
is like asking:

> hey git, what has to happen to **branch1** (on left) to make it look like the **branch2** on the **right**?


