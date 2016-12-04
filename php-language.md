[Back to home](Home)

PHP Language Reference 
======================

How to return the first value of an array
--------------------------------------------

```
<?php
$array = array(
  4 => 1,
  2 => 6
);

/*
  Just to be safe
*/
reset($array);

/*
  Get first value
*/
echo current($array), PHP_EOL ;

/*
  Get key for first value
*/
echo key($array), PHP_EOL ;

```

------------------------------------------------------------------------------
Dealing with Dates and Time in PHP - including timezone and locale info
------------------------------------------------------------------------

* [php-dates-time](php-dates-time) - Currently also includes **locale** and **timezone** info