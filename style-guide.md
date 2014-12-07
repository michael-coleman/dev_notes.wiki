[Back to home](Home.md) | [Back to design](design.md)

# beginnings of a formalised style structure / pattern - for CSS and HTML

My basic format for organising and structuring my CSS and HTML modules has so far been influenced and based upon 

* bootstraps structure (as the framework I use thats obvious) and also 
* this SMACSS style guide - <http://smacss.com/book/categorizing>  

**********

## Organising CSS / LESS style sheets

### Base styles
This is pretty much as per the SMACSS base style rules - as Jonathan Snook says , They are almost exclusively single HTML element selectors, and as such (unless/until they get overridden of course)

* **are styled the same no matter where they apear in the page** - i.e. if you define a rule `H3 { color : green ; } ` it wil be green no matter if its buried inside divs, inside a span in the body etc, and those elements have their own rules because the rules is more specific than the rules it would otherwise inherit from its parents