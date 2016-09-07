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