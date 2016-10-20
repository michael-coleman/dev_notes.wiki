[Back to home](Home)

HTML
=====

Using HTML entities and unicode characters
-----------------------------------------------

This page gives an explanation of the format used, i.e. 

* *numeric character reference* and  
* *character entity reference* and 
* a reference list  
https://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references#Character_entity_references_in_HTML
 
https://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references  
e.g.

### Character reference overview
A **numeric character reference** refers to a character by its Universal Character Set/Unicode code point, and uses the format

    &#nnnn;
or

    &#xhhhh;

where nnnn is the code point in decimal form, and hhhh is the code point in hexadecimal form. The nnnn or hhhh may be any number of digits and may include leading zeros. The hhhh may mix uppercase and lowercase, though uppercase is the usual style.  
In contrast, a **character entity reference** refers to a character by the **name of an entity** which has the desired character as its replacement text. The entity must either be predefined (built into the markup language) or explicitly declared in a Document Type Definition (DTD). The format is the same as for any entity reference:

    &name;

e.g. `&raquo;` or `&nbsp;`  
where name is the case-sensitive name of the entity. The semicolon is required.

--------------------------------------------------------------------------------------
HTML and unicode
-----------------

https://en.wikipedia.org/wiki/Unicode_and_HTML


