[Back to home](Home)

Mysql
=====

MySQL learning resources
--------------------------

* Lynda.com SQL concepts - <https://www.youtube.com/playlist?list=PLaP4v5No8MY4HNLYB8YHnUKGk5qyIz-2_>
* Linux sysadmin stuff - <https://www.youtube.com/playlist?list=PLMDfT0LnMFdMzRjAMgSQ1d5AKvr5d4zDf>

-----------------------------------------------------------------------------------
Configuration
--------------

* [configuring mysql](configuring-mysql) - including custom mysql client configs

------------------------------------------------------------------------------------
Remote Connecting
------------------

* [Allowing remote users to connect](mysql-admin) - Allowing remote users to connect

------------------------------------------------------------------------------------
MySQL - command line tool
-------------------------

### show currently connected user@host + currently selected database.  
note: 

* needs to go in `[mysql]` section of my.cnf
* need to reload mysql afterwards

```
# File: /etc/mysql/my.cnf
[mysql] 
# .... existing [mysql] section content ....
# Mikes custom mysql prompt
prompt=(\\u@\\h) [\\d]>\\_
```

### Set pager

* pager on - `pager less -S`
* pager off - `pager`

### allow tab autocompletion
only seems to provide autocompletion for columns on a table , but double tab seems to show alot of options
see this <http://stackoverflow.com/questions/8332338/autocompletion-in-the-mysql-command-line-client>

-------------------------------------------------------------------------------
Logging
-------

* [logging](mysql-logging) - info on how to get mysql to start logging properly

-------------------------------------------------------------------------------
How to create a trigger
-----------------------

* [creating-triggers](creating-triggers)

------------------------------------------------------------------------------
How to back up databases
------------------------

* [Backing up mysql databases](mysql-backingup)

------------------------------------------------------------------------------
mysqldiff
----------

* [mysqldiff](mysqldiff)

