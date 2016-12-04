[Back to home](Home)

PHP how to guides
==================

Working with DOMDocument
-------------------------

example

```
<?php

error_reporting(1);

$html = file_get_contents("http://example.com");

$document = new DOMDocument();
$document->loadHTML($html);

$xpath = new DOMXPath($document);

$node_list = $xpath->query('//*[@id="rate-category"]');

// example to show DOMNodeList has a length property
/* echo "nodelist length is: " . $node_list->length; */

// dump the value of the DOMNode at index(0) in full HTML/XML form, 
// more info about how to get a DOMNode from the DOMNodeList at:
// http://php.net/manual/en/domnodelist.item.php

// this is not necessary:
// echo $node_list->item(0)->ownerDocument->saveHTML($node_list->item(0));
// instead use
echo $document->saveHTML($node_list->item(0));

// dump/print the entire document as HTML formatted output
/* echo $document->saveHTML(); */

```

-------------------------------------------------------------------------------
Location - identify the location of visitors
-----------------------------------------------

You can use **freegeoip.net**

e.g.

* <https://freegeoip.net/json/123.100.82.225>

* Cat5 tv tutorial intro - <https://www.youtube.com/watch?v=Ez114E_5I-o>

Note: you could possibly also `shell_exec('geoiplookup 123.123.12.1')` for simple reverse lookup on the IP address but if you need to get more attributes, then better to use php to retrieve json and parse the json into an object. 


### This is javascript not PHP technology, but you can alternatively use

* Location services - <https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/Using_geolocation>