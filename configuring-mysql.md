[Back to home](Home.md) | [Back to MySQL](mysql.md)

# Configuring MySQL

## show currently connected user@host + currently selected database.  
note: needs to go in `[mysql]` section of my.cnf
```
# File: /etc/mysql/my.cnf
[mysql] 
# Mikes custom mysql prompt
121 prompt=(\\u@\\h) [\\d]>\\_
```
### allow tab autocompletion
This doesnt seem to work that well, at best it only seems to provide autocompletion for columns on a table
see this <http://stackoverflow.com/questions/8332338/autocompletion-in-the-mysql-command-line-client>