[Back to home](Home.md) | [Back to design](design.md)

# beginnings of a formalised style structure / pattern - for CSS and HTML 
###  i.e.  Organising CSS / LESS style sheets

My basic format for organising and structuring my CSS and HTML modules has so far been influenced and based upon 

* bootstraps structure (as the framework I use thats obvious) and also 
* this SMACSS style guide - <http://smacss.com/book/categorizing>  

**********

# Categorisation / grouping of, and naming conventions for CSS rules

This page describes the methods of the SMACSS system - in regards to 

* Grouping / categorising  CSS rules
* Naming conventions which help
    * recognise which group they belong 
    * identify WHAT the rules should do (intent)

## Semantic style rules
The SMACSS system below are based on the idea that style rules should be fairly **semantic** i.e. that the class, id names *describe* what they do, identify the module/group/compont etc they belong to .  
Bootstraps naming conventions, seem to be very similar, however, if you want to use your own purely semantic markup, would need to completely define your own rules, rather than use bootstraps existing rules, as this guy does 
[in this tutorial](https://www.youtube.com/watch?v=34yWSY0qnVY) - easy dev tuts - advanced bootstrap tutorial.  
.  
So for example , if you wanted to define a header, according the SMACSS system you would use something like,

```
.layout-header {
// .......
}
```
But if bootstrap doesn't have a pre-existing semantic class or HTML5 name e.g. is there an element `<header>` tag for headers?? then you would need to use a generic bootstrap layout class like `.container-fluid`, not a big deal but something to watch out for

********

## Themes

Theses are design alterations that can affect layouts and modules
e.g. within Quote NOW, could have a "Marketing / WOW factor" type theme and also a more subdued "User manual / Documentation" theme.

********

## Base styles
per the SMACSS base style rules , They are almost exclusively single HTML element selectors, and as such (unless/until they get overridden of course)

* **are styled the same no matter where they appear on any/all  pages of the web site ** - i.e. if you define a rule `h3 { color : green ; } ` it will be green no matter if its buried inside divs, inside a span in the body etc.  
Because even if those elements have their own rules because the rules of the `h3` is more specific than the rules it would otherwise inherit from its parents

* Within Bootstrap this basically is the `normalise.less` file
* (obviously) - no custom naming convention - names (HTML elements) already defined 

*********

## Layout

Define the major sections of the page/site - including
#### Header, footer, main, sidebar
## Naming convention
e.g.
```
.layout-header { ... }  
.layout-footer { .... }
```
or 
```
.grid { ... }
.grid-column { ... }
```
***********

## Modules 

Basically items/components that live inside the layout elements
If you needed a items within a module to have its own styling it would be considered a ** Submodule**

```
.btn {}
.btn-default {}
.btn-callToAction {}
```
## Submodules -
Where format is **`.<module>-<submodule>`**

```
#!css

// module (modal)
.modal {} 
// Submodules
.modal-head {} 
.modal-body {}

```

********

## States

* Layouts and modules can exist with different states
* A module could be hidden, active, collapsed or expanded

`.is` prefix helps indicate state, also indicates a  possible **javascript** dependency

```
.is-hidden {}
.is-btn-active {}
.is-panel-collapsed {}
```
NOTE: if state is applicable to module - then module gets included in class name e.g  **`.is-btn-active`**

***********

## Theme

```
.theme-background {}

.theme-border {}
```
in case of hierarchy e.g. font 
```
.font-1 {}
.font-2 {}
```

