# Personal dev docs

Notes: 

* ideally this list is ordered alphabetically
* When a topic is split into multiple pages with the links to those pages on a parent menu, it can become obscured about what is in each child page, when that happens child list items on the parent menu below each link should be used to show the actual topics covered in the page (as the way BASH utilities and scripting section is currently)
* To minimise the time spent on these documents and to make maximum use of any good quality documentation these documents should only be used when the parent documentation is lacking.  
To that end.
    * each topic should have a prominently labelled and easily accessable section noting official and good quality resource as much as possible
    * where a more specific topic is covered elsewhere links should be made to the topic, but a link just placed in the middle of a page is often not sufficient enough to convince its worth checking out the topic, so similar to putting labels on the parent menu of a topic split over multiple pages, info about what is actually contained at the link destination should be provided so you have some idea whether you are wasting your time clicking to the resource or not. 

********
## Bash utilities and scripting

* [General Shell Tools / commands](shell-tools.md) - including
    * [rsync](rsync.md) .........................| `wget` ............................................................| `cp`, `mv`, `rm`
    * `nmap`.........................| `curl` (command line - see php....................|
    * `netstat`....................| section for PHP version)...............................| `diff`
    * `find`..........................| `/dev/null`  ...................................................| `alias` command  
.  

* [Shell text manipulators](shell-text.md) - including
    * `grep` , `egrep`
    * `awk`
    * `sed` 
    * **Pagers**
    * `less`, `zless` - including using `zless` to view mulitple log files in a single screen
    * How to count number of lines of code in a directory - using `find`, `xargs` and `wc`  
.
* [Bash](bash-scripting.md) - items related to bash command language interpreter itself, e.g.
    * Bash scripting - resources, example code snippets etc
    * bash builtin's - e.g. `pushd`,`popd`, `dirs`, `type` etc 
    * [Using Cron](cron.md) - this may be better somewhere else e.g. *server* - I just have it here because cron is usually used in conjunction with writing a script
    * command line shortcut keys  
.  
* [Shell combination commands](shell-combos.md) - common and useful commands which combine multiple shell programs  
.
* **tmux**
    * Introduction - <https://www.youtube.com/watch?v=BHhA_ZKjyxo>
    * Introduction - <https://www.youtube.com/watch?v=ZNM1KfqpyGo>
    * Screen vs tmux - <https://www.youtube.com/watch?v=QxTse5Elq8s>

**********

## Database

* [MySQL](mysql.md)
* [phpmyadmin](phpmyadmin.md)

*********
## Grunt

* [Grunt Task Runner](grunt.md)


***********
## Miscellaneous

* [Backing up files/DB's on a remote server](server-backup.md)  -  i.e. scheduled script which backs up files and / or databases and then getting those backup files off server **Maybe this should be in server section?**
* Bitbucket - markdown guide **GOOD - ULTIMATE GUIDE** - <https://bitbucket.org/tutorials/markdowndemo>

********
## Node JS +  NPM

* [node](node.md)

*******
## Networking

* [General networking](networking.md) - all networking stuff, including
    * Routers
    * Wifi

*******
## Paypal

* [Paypal](paypal.md)


********
## PHP

* [php](php.md) - Home - All PHP documentation

********** 
## Security

* [security](security.md)

**************
## Server

* [Server Administration](server.md) - General administration and installation of the **core/base** server components. More specific components e.g. Apache/Nginx, PHP, MySQL, BASH scripting etc, even Ubuntu will likely still have their own sections/pages)

************
## Text editors / IDE's

* [Vim](vim.md)
* [Phpstorm](phpstorm.md)

*************
## Ubuntu (How to's etc)

* [Ubuntu](ubuntu.md)

********

## Web Design and CSS

* [Web Design](design.md) - "Mikes web design section"
* [CSS](css.md) - technical aspects of CSS & LESS

********

## Webservers - Apache and nginx

* [Apache web server](apache.md) - **Everything** to do with apache is here (except install - which is available online usually)
* [nginx](nginx.md) - all nginx setup and config etc
* Generic webserver issues
    * [/etc/hosts](etc-hosts.md) - Configuring `/etc/hosts`  with example
    * Note: `namei -l <path>` is good for debugging 403 forbidden errors.
    * Managing user permissions
        * creating a user `deployer` and adding to a group `admin` - <https://youtu.be/TIaBrUo2944?t=2m27s>
        * giving a group permissions on a web directory - <https://youtu.be/CV8k3vHO9VM?t=54s>
        * **(Fancy way to do it)** - <http://serverfault.com/questions/6895/whats-the-best-way-of-handling-permissions-for-apache2s-user-www-data-in-var>
        * JREAM video tut - <https://www.youtube.com/watch?v=ltjpW_5NRxU>


