[Back to home](Home.md) | [Back to design](design.md)

# beginnings of a personalised structure / process - for CSS and HTML 
###  i.e.  Organising CSS / LESS style sheets

My basic format for organising and structuring my CSS and HTML modules has so far been influenced and based upon 

* bootstraps structure (as the framework I use thats obvious) and also 
* this SMACSS style guide - <http://smacss.com/book/categorizing>  

**********

##  file structure and organisation
When considering how to structure and  organise custom stylesheet files, generally go with structure that is the easiest to understand and to find files, consider the following:

### How many files are needed? - i.e. when you dont have too many rules could 

* keep one stylesheet and break items into sections (generally only a single, basic web page would be this simple) , otherwise example structure (basically based on SMACSS)

```
--| base.less
  | layout.less
  | state.less
  / modules -- /    (if modules stylesheet files are getting to long could break them into seperate files like this)
                      | btn.less 
                      | modal.less
```
Generally I wouldn't worry TOO much about file organisation as ultimately - it is kind of an organisation thing - its not a critical / breaking requirement , if your stylesheets are super organised.


* [example SCSS file organisation](https://www.youtube.com/watch?v=34yWSY0qnVY) - easy dev tuts - advanced bootstrap tutorial

**********

## Do I include
