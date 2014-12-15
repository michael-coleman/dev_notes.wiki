[Back to home](Home.md) | [Back to mysql](mysql.md)


# Backing up mysql

Note lots in info about backing up mysql at [quad legacy repo wiki](https://bitbucket.org/MichaelColeman/quad-legacy-database/wiki/Home)
************

## Back up all databases

To back up ALL databases on a server - this will output to screen (std out):
~~~~
mysqldump -u root -p --all-databases
~~~~
to back up all databases into a file:
~~~~
mysqldump -u root -p --all-databases > filename.sql
~~~~

