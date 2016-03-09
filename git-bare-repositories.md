[Back to home](Home.md) | [Back to git](git.md)

# Bare repos

------

in a bare repo there is no `.git` directory created. Instead, the files normally in the `.git` directory are placed in the top-level directory where the working directory would normally be.

## What is the point of bare repos?

Basically if you are sharing a repository with others, if it is not a `--bare` repo, the repo gets affected by pushes to it

* explanation - <http://www.gitguys.com/topics/shared-repositories-should-be-bare-repositories/> 

Another explnation from - <https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-init>

>The --bare flag creates a repository that doesn’t have a working directory, making it impossible  
> to edit files and commit changes in that repository. Central repositories should always be  
> created as bare repositories because pushing branches to a non-bare repository has the potential  
> to overwrite changes. Think of --bare as a way to mark a repository as a storage facility,  
> opposed to a development environment. This means that for virtually all Git workflows, the  
> central repository is bare, and developers local repositories are non-bare.

another definition

> In Mercurial and Bazaar when you initialize a repository it can serve as a remote repository  
> by default, and anyone with write access to the repository can push changes into it.  
> In Git that's not possible unless the repository is initialized as a "bare" repository.

* <http://bitflop.com/tutorials/git-bare-vs-non-bare-repositories.html>
