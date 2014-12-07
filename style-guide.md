[Back to home](Home.md) | [Back to design](design.md)

# beginnings of a formalised style structure / pattern - for CSS and HTML 
###  i.e.  Organising CSS / LESS style sheets

My basic format for organising and structuring my CSS and HTML modules has so far been influenced and based upon 

* bootstraps structure (as the framework I use thats obvious) and also 
* this SMACSS style guide - <http://smacss.com/book/categorizing>  

**********

# Categories of CSS

*************

## Base styles
This is pretty much as per the SMACSS base style rules - as Jonathan Snook says , They are almost exclusively single HTML element selectors, and as such (unless/until they get overridden of course)

* **are styled the same no matter where they appear on any/all  pages of the web site ** - i.e. if you define a rule `h3 { color : green ; } ` it will be green no matter if its buried inside divs, inside a span in the body etc.  
Because even if those elements have their own rules because the rules of the `h3` is more specific than the rules it would otherwise inherit from its parents

Within Bootstrap this basically is the `normalise.less` file

*************

## Layout

Define the major sections of the page/site - including
#### Header, footer, main, sidebar

*******

## Modules 

Basically items/components that live inside the layout elements
If you needed a items within a module to have its own styling it would be considered a:
#### Submodule

*********

## States

* Layouts and modules can exist with different states
* A module could be hidden, active, collapsed or expanded

********

## Themes

Theses are design alterations that can affect layouts and modules
e.g. within Quote NOW, could have a "Marketing / WOW factor" type theme and also a more subdued "User manual / Documentation" theme.

***********

# Naming Conventions

********

When looking at writing rules for the above categories, good to have a naming convention in mind that helps clarify intent for rules etc

********

## Base 
names (HTML elements) already defined - no naming convention

*********

## Layout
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

