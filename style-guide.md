[Back to home](Home.md) | [Back to design](design.md)

# beginnings of a personalised structure / process - for CSS and HTML 
###  i.e.  Organising CSS / LESS style sheets

My basic format for organising and structuring my CSS and HTML modules has so far been influenced and based upon 

* bootstraps structure (as the framework I use thats obvious) and also 
* this SMACSS style guide - <http://smacss.com/book/categorizing>  

**********
# Questions

## How do I use these SMACSS categories regarding features, like nav, sidebar etc?
e.g. do I apply the SMACSS categories at a global level  i.e.
```
base ----| // all elements described here is a reset file
layout --| // layout rules relating to ALL features in here e.g.
-----------| layout-navigatio rules
-----------| layout-footer -rules
-----------| layout-sidebar - rules
modules| ALL modules layout here
-----------| modal-header rules
-----------| modal-body - rules
-----------| footer-heading rules
-----------| footer-button -rules

```

Or do I use the SMACSS  where some are applied globally (base styles) and/or as essentially sub-categories within "feature"  categories? i.e.

```
Global rules
base styles

Feature - Navigation

navigation |
--------------| navigation-layout
--------------| navigation-modules
--------------| navigation-state
footer------|
--------------| footer-layout
--------------| footer-modules
--------------| footer-state
```

## Working solution
Im thinking that the answer basically is use both i.e.

* The **preferred method** should always be to write rules that can be applied in as generic a manner as possible, which can be shared by components. And therefore, use put generic rules in generic sections, however:
* If the various style rules apply **specifically** to that element/feature and **only** to that feature - **put the rules, layout, states, module specific (obviously) rules into the "modules" section** - because it keeps them all in one easy to find location - rather than scattered across stylesheets


*********
##  Custom stylesheet file structure and organisation
When considering how to structure and  organise custom stylesheet files (as opposed to the stylesheets pre-defined by bootstrap) , generally go with structure that is the easiest to understand and to find files, consider the following:
, How many files, features, do you need to account for? 

### Simple example

* keep one stylesheet and break items into sections (generally only a single, basic web page would be this simple) , otherwise example structure (basically based on SMACSS) could be:

### simplest - single file - rules grouped / labelled within
[example from bootstraps "dashboard" theme](http://getbootstrap.com/examples/dashboard/dashboard.css)
```
// file - main.less or dashboard.css or login.css etc

/*
 * Base styles
 */

/* Move down content because we have a fixed navbar that is 50px tall */
body {
 
}

/*
 * Layout
 */

/* Hide for mobile, show later */
.sidebar {

}
@media (min-width: 768px) {

  }
}
/*
 * Global add-ons
 */
.sub-header {
  
}




/* Sidebar navigation */
.nav-sidebar {
}
.nav-sidebar > li > a {

}


/*
 * Main content
 */

.main {
  padding: 20px;
}


/*
 * Placeholder dashboard ideas
 */

.placeholder {
  margin-bottom: 20px;
}
```

## when you start to get greater number of style rules
```
base.less
layout.less
state.less
modules
```

## even more
```
base.less
layout.less
state.less
/ modules -- /    (if modules stylesheet files are getting to long could break them into seperate files like this)
----------------| btn.less 
----------------| modal.less
```




Generally I wouldn't worry TOO much about file organisation as ultimately - it is kind of an organisation thing - its not a critical / breaking requirement , if your stylesheets are super organised.
Of course, this all needs to be reconcilled against bootstra

* [example SCSS file organisation](https://www.youtube.com/watch?v=34yWSY0qnVY) - easy dev tuts - advanced bootstrap tutorial

**********

## Do I include
