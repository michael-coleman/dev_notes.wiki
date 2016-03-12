[Back to home](Home)

CSS
====

## CSS learning resources

* Good Youtube channel - [CSS HTML training](https://www.youtube.com/channel/UC_QUgy0u6JaCXk46w-hVE8g)

------
## Organising CSS

* [Reference - SMACSS system](reference-style-organisation) - SMACSS - Categories and naming conventions


----------------------------------------------------------------

z index
--------

By default **positioned** (i.e. absolute or fixed - I guess relative too?) elements are stacked on top of each other depending on the order in which they appear in the code, with the last elements on the top.  
Each elements z axis position (into/out of the page) is relative to its **initial stacking context**.  
An element even if it has a z index of -1,000,000 will never go further behind its initial stacking context.

### When are new "initial stacking contexts" created?

A stacking context is formed, anywhere in the document, by any element which is either

* the root element (HTML),
* positioned (absolutely or relatively) with a z-index value other than "auto",
* a flex item with a z-index value other than "auto",that is the parent element display: flex|inline-flex,
* elements with an opacity value less than 1. (See the specification for opacity),
* elements with a transform value other than "none",
* elements with a mix-blend-mode value other than "normal",
* elements with a filter value other than "none",
* elements with a perspective value other than "none",
* elements with isolation set to "isolate",
* position: fixed
* specifying any attribute above in will-change even if you don't specify values for these attributes directly (See this post)
* elements with -webkit-overflow-scrolling set to "touch"


----------------------------------------------------------------

Relationship between HTML and viewport - <http://www.quirksmode.org/mobile/viewports.html>

