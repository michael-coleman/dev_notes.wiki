# Personal dev docs

Note: ideally this list is ordered alphabetically

********
## Bash utilities and scripting

* [General Shell Tools / commands](shell-tools.md) - including
    * [rsync](rsync.md) 
    * `nmap`
    * `netstat`
    * `find`  
.  

* [Shell text manipulators](shell-text.md) - including
    * `grep` , `egrep`
    * `awk` - no entries yet but they should go here
    * `sed` - no entries yet but they should go here
    * **Pagers**
    * `less`, `zless` - including using `zless` to view mulitple log files in a single screen
    * How to count number of lines of code in a directory - using `find`, `xargs` and `wc`  
.
* [Bash scripting](bash-scripting.md) - Bash scripting resources, example code snippets etc

**********

## Database

* [MySQL](mysql.md)
* [phpmyadmin](phpmyadmin.md)

***********
## Miscellaneous

* [Using Cron - esp for running backups](cron.md)
* [Backing up files/DB's on a remote server](server-backup.md)  -  i.e. scheduled script which backs up files and / or databases and then getting those backup files off server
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

* [Checklist for new server "base" builds](server-checklist.md) - Considerations and to do list of items when building a new server
* [LAMP install](lamp-install.md) - the apache, mysql php installs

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


