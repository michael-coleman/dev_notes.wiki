[Back to home](Home.md) | [design](design.md)

# depth-of-applicability

Limit the impact the CSS has on the HTML

## Too many selectors

```
#!css

#comments .comment .meta .authorname { ... }
```

HTML and CSS are too nested and coupled together, and if HTML is changed, CSS styles will need to be re-written.  
should reduce selectors - to as close to one as possible e.g.
```
#! CSS
.comment { ... }
.comment-author { ... }
```




