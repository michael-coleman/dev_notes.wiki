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

Git will use vimdiff by default - with no config required, e.g. if you run

```
git difftool [--staged | --HEAD] 
```
it will default to using `vimdiff` anyway!  
Note: if you are in a merge conflict above command wont do anything

There are a couple of worthwhile additions to this setup however, e.g.:
.  

### explicitly configure git so that `vimdiff` is used when `git difftool` is run

This may be useful if

* you need to explicitly configure git
* **its possible that this command may remove the prompt to launch `vimdiff`**  
i.e. when you run `git difftool [--staged]` and you havent configured a difftool, git gives you a prompt with a bunch of guff

> This message is displayed because 'diff.tool' is not configured.
> blah blah...

but you will still be prompted 
```
Viewing (1/1): 'text.txt'
Launch 'vimdiff' [Y/n]: 
2 files to edit
```


simply run
```
git config diff.tool vimdiff
```
or use the `--global` flag or whatever it is to update the user level setting

* source - <http://stackoverflow.com/a/3713803/4668401>

To invoke: `git difftool` and use in the same way you would otherwise use `git diff`


******

### Configure git to use `vimdiff` as the *default* format for diffing - **not recommended**
this is only really here for reference purposes

* how to guide - <https://technotales.wordpress.com/2009/05/17/git-diff-with-vimdiff/>

Not recommended as 

* its a bit hacky i.e. yuo need to rewrite to achieve syntax highlighting
* you lose auto completion on options e.g. `git diff --stag`(pressing `tab` would normally autocomplete)
* difficult to setup and implement in a build script
* you simply get this with `git difftool` anyway!
* you lose the regular diff option
