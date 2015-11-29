[Back to home](Home.md)

# Mysql

* [configuring mysql](configuring-mysql.md) - including custom mysql client configs

* [Allowing remote users to connect](mysql-admin.md) - Allowing remote users to connect

**********
## MySQL - command line tool

## show currently connected user@host + currently selected database.  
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

***********
## Logging

* [logging](mysql-logging.md) - info on how to get mysql to start logging properly

***********
## How to create a trigger

* [creating-triggers](creating-triggers.md)

***********

## How to back up databases

* [Backing up mysql databases](mysql-backingup.md)

***********
## mysqldiff

* [mysqldiff](mysqldiff.md)