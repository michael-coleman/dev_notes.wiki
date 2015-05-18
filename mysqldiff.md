[Back to home](Home.md) | [Back to mysql](mysql.md)


# mysqldiff

*************

#### Docs - command line utility version

* <http://dev.mysql.com/doc/mysql-utilities/1.3/en/mysqldiff.html>

#### How to authenticate user on DB

* <http://stackoverflow.com/questions/29700276/how-to-use-mysqldiff-when-the-database-user-requires-a-password>

#### How to overcome "objects not appearing in either database produce an error"

use `--force` option, per

*<http://serverfault.com/questions/692728/what-is-the-next-step-to-take-when-receiving-this-mysqldiff-error/692731?noredirect=1#comment854311_692731>

## Usage

#### to perform basic list of differences
```
mysqldiff --force  --server1=root:<password>@localhost dev_si_brand_new:prod_si
```

#### produce SQL to create patch
note: as per docs you may be able to control the "direction" the diff'ing SQL with `--changes-for=server1`, however my testing showed that using the `--changes-for=server1` option produced no difference.  
What worked for me was `--difftype=sql` i.e.
```
mysqldiff --force --difftype=sql  --server1=root:d3velopment@localhost dev_si_brand_new:prod_si
```
 



