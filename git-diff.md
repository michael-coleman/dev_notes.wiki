[back to home](Home.md) | [back to git](git.md)

# git diff

******

## Interpreting diff output

* How to read a diff - general concepts - <http://www.git-tower.com/learn/git/ebook/command-line/advanced-topics/diffs>
* Interpreting chunk headers (i.e. the `@@ -1,4 +1,5 @@` parts) -  
**Note I suspect the reason the numbers dont always add up properly is because the changeset will have typically have caused the number of lines to have changed!!** - <http://stackoverflow.com/a/8558896>

******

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

******

## Viewing diffs with vimdiff

There are a couple of ways you can configure this:

* Configure git to use `vimdiff` as the *default* format for diffing
* configure git so that `vimdiff` is only used with the `git difftool` command  
(has the advantage that autocomplete functionality is retained in diff and dont have to hash together a bash function in `.bashrc` for viewing diffs in regular format)  
.  

### Configure git to use `vimdiff` as the *default* format for diffing

* <https://technotales.wordpress.com/2009/05/17/git-diff-with-vimdiff/>

If git is configured to use `vimdiff` as shown above, this command works if you want to see a "normal" diff output
```
git diff --no-ext-diff --color=always <target> | less
```
or put in `.bashrc`
```
# provide "normal" diff functionality
function gdiff() {
    git diff --no-ext-diff --color=always "$@" | less
}
```
.  

### configure git so that `vimdiff` is only used with the `git difftool` command

simply run
```
git config diff.tool vimdiff
```

* source - <http://stackoverflow.com/a/3713803/4668401>

To invoke: `git difftool` and use in the same way you would otherwise use `git diff`