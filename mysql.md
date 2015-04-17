[Back to home](Home.md)

# Mysql

* [configuring mysql](configuring-mysql.md) - including custom mysql client configs

* [Allowing remote users to connect](mysql-admin.md) - Allowing remote users to connect

**********
## MySQL - command line tool

## show currently connected user@host + currently selected database.  
note: needs to go in `[mysql]` section of my.cnf
```
# File: /etc/mysql/my.cnf
[mysql] 
# Mikes custom mysql prompt
121 prompt=(\\u@\\h) [\\d]>\\_
```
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

#### Docs - command line utility version

* <http://dev.mysql.com/doc/mysql-utilities/1.3/en/mysqldiff.html>

#### Docs - workbench version

* <https://dev.mysql.com/doc/workbench/en/wb-database-synchronization.html>

#### How to authenticate user on DB

* <http://stackoverflow.com/questions/29700276/how-to-use-mysqldiff-when-the-database-user-requires-a-password>