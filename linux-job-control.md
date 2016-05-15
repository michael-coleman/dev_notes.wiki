[back to home](Home) | [back to linux sysadmin](linux-system-admin)

Job control
===========

* **excellent excellent overview of disown, bg, nohup etc - <http://unix.stackexchange.com/a/148698/106525>
* also run: `man bash | less '+/^\w*JOB CONTROL'`

---------------------------------------------------------------------------

When you start an interactive shell, it gets its file descriptors connected
to a terminal.  
When it spawns a child the child gets connected to the same terminal.  
