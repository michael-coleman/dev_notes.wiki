[Back to home](Home.md)

# mysql-admin

*******

## Allowing remote user access MySQL

* configure `/etc/mysql/my.ini` - or what ever config file is - to allow remote connections
* Restart mysql
* Open firewall
* Assign user with remote host access permissions -** NOTE:** when modifying privileges with  phpmyadmin need to reload the privileges before they can take effect e.g. either use: `FLUSH PRIVILEDGES;` , reload the mysql server or find the "reload privileges" button in phpmyadmin

**Note:** users permissions should be such that they cant see/interfere with other databases on the server

## Resources

* see thread here for more info <http://dba.stackexchange.com/questions/72142/how-do-i-allow-remote-mysql-access-to-all-users>
* [video overview mysql priviledges](https://www.youtube.com/watch?v=t99IpqN4yJ8)
