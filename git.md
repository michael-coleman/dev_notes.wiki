[Back to home](Home.md)

# git

******

## Git concepts and definitions

* [Git concepts and definitions](git-concepts-definitions.md)
    * git tree
    * Working Tree

### git tree

* official online docs - <https://git-scm.com/book/en/v2/Git-Internals-Git-Objects> 
* git guys - <http://www.gitguys.com/topics/git-object-tree/>

.  

### What is the Working Tree?
When you work on changes in your working directory, you're preparing a change set to be committed. Since a commit is a reference to a Tree object, you're basically preparing a tree to be committed. Some of the changes you've made have been registered as changes-to-be- committed by issuing "git add" and "git remove". This effectively changed the Git Index talked about earlier. Some files you've changed have not been registered yet. The tree that will be made from the all of the changes, registered or not, in the working directory is referred to the Working Tree.

* Source- <http://asafmjavacorner.blogspot.co.nz/2010/09/git-index-and-working-tree-what-are.html>

.  
******

## Branching

* [git branching](git-branching.md)

******

## git diff 

* How to read a diff - general concepts - <http://www.git-tower.com/learn/git/ebook/command-line/advanced-topics/diffs>
* Interpreting chunk headers (i.e. the `@@ -1,4 +1,5 @@` parts) -  
**Note I suspect the reason the numbers dont always add up properly is because the changeset will have typically have caused the number of lines to have changed!!** - <http://stackoverflow.com/a/8558896>

******

## Merging

### Dealing with merge conflicts

* random article - not sure if any good - <http://www.git-tower.com/learn/git/ebook/command-line/advanced-topics/merge-conflicts#start>

******

## remotes

* [git-remotes](git-remotes.md)
