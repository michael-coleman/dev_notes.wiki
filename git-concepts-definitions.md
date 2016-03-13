[back to home](Home) | [back to git](git)

------

### git tree

* official online docs - <https://git-scm.com/book/en/v2/Git-Internals-Git-Objects> 
* git guys - <http://www.gitguys.com/topics/git-object-tree/>

.  

### What is the Working Tree?
When you work on changes in your working directory, you're preparing a change set to be committed. Since a commit is a reference to a Tree object, you're basically preparing a tree to be committed. Some of the changes you've made have been registered as changes-to-be- committed by issuing "git add" and "git remove". This effectively changed the Git Index talked about earlier. Some files you've changed have not been registered yet. The tree that will be made from the all of the changes, registered or not, in the working directory is referred to the Working Tree.

* Source- <http://asafmjavacorner.blogspot.co.nz/2010/09/git-index-and-working-tree-what-are.html>

-------------------------------------------------------------------------------------------------


reflog / refspec
----------------

It seems the reflog controls what branches are pull (and pushed?) to when  
`git push REMOTE BRANCH` is run, according to [git book](https://git-scm.com/book/en/v2/Git-Internals-The-Refspec)


> If you want Git instead to pull down only the master branch each time, and not every other branch on the remote server, you can change the fetch line from something like

    fetch = +refs/heads/*:refs/remotes/origin/*

 to

    fetch = +refs/heads/master:refs/remotes/origin/master 

* <https://git-scm.com/book/en/v2/Git-Internals-The-Refspec>


