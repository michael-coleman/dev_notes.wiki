[Back to home](Home.md) | [Back to git](git.md)

# Bare repos

******

in a bare repo there is no `.git` directory created. Instead, the files normally in the `.git` directory are placed in the top-level directory where the working directory would normally be.

## What is the point of bare repos?

> In Mercurial and Bazaar when you initialize a repository it can serve as a remote repository  
> by default, and anyone with write access to the repository can push changes into it.  
> In Git that's not possible unless the repository is initialized as a "bare" repository.

* <http://bitflop.com/tutorials/git-bare-vs-non-bare-repositories.html>