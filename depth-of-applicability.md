[Back to home](Home.md) | [design](design.md)

# depth-of-applicability

Limit the impact the CSS has on the HTML

********

## Too many selectors

```
#!css

#comments .comment .meta .authorname { ... }
```

HTML and CSS are too nested and coupled together, and if HTML is changed, CSS styles will need to be re-written.  
should reduce selectors - to as close to one as possible e.g.
```
#!css
.comment { ... }
.comment-author { ... }
```

********

## Descendant selectors
```
#!css
.nav {.. }
.nav li { ... }

```
.  
example with HTML - `.nav li { float: left; }`
```
#!html
<ul class="nav">
    <li><a href="">Home</a></li>
    <li><a href="">.......</a></li>
    <li><a href="">........</a></li>
</ul>
```
if need to modify to nested dropdown..... e.g.
```
#!html
<ul class="nav">
    <li><a href="">Home</a></li>
    <li><a href="">.......</a></li>
        <ul>
            <li><a href="">.....</a></li>
            <li><a href="">.......</a></li>
        </ul>
    <li><a href="">........</a></li>
</ul>
```
### Would need to rewrite CSS rules to accomodate HTML changes
```
#!css
.nav {}
.nav li { float : left; }
.nav li ul li { float : none; }
```
###  Instead - use child selectors
e.g.
```
#!css
.nav > li { float : left; }
.menu > li {.. }
```
in order to target HTML elements (added `.menu`)

```
#!html
<ul class="nav">
    <li><a href="">Home</a></li>
    <li><a href="">.......</a></li>
        <ul class="menu">
            <li><a href="">.....</a></li>
            <li><a href="">.......</a></li>
        </ul>
    <li><a href="">........</a></li>
</ul>
```
