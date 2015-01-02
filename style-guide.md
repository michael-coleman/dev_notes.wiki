[Back to home](Home.md) | [Back to design](design.md)

# beginnings of a personalised structure / process - for CSS and HTML 
###  i.e.  Organising CSS / LESS style sheets

My basic format for organising and structuring my CSS and HTML modules has so far been influenced and based upon 

* bootstraps structure (as the framework I use thats obvious) and also 
* this SMACSS style guide - <http://smacss.com/book/categorizing>  

**********
# Questions

## When organising style rules into categories especially regarding features, like nav, sidebar etc?
e.g. 
If I have a module "basic marketing callout" - with a heading, text and image inside a panel,
do I distribute the "basic marketing callout" rule sets across categories and files
or do I keep a rules and their properties within a file/category dedicated to "basic marketing callout"


**Answer: Ideally as many rules as possible should be obtained from pre-written core/global rule sets.  
Also, because a rule set will contain rules that belong to many global categories - the **only possible** place that makes sense is to dedicate a category/file to a module.  
e.g. consider the panel from the "basic marleting callout"


```
. marketing-panel {
// rules related to LAYOUT 
// rules related to TYPOGRAPHY
// rules related to COLOR
// rules related to BORDERS
}
```
Basically because the rule set traverses ALL categories of CSS rules - they **have to be dedicated to a new category for the module**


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
