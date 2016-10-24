[back to home](Home) | [Back to css](css)

z index - and general stacking order of HTML elements
=====================================================

Learning resources
------------------

* MDN Guide article on how z-index and related concepts work:  
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Positioning/Understanding_z_index

Introduction
--------------
Z-index can be set on any **positioned element** and has three possible values:

    auto | <integer> | inherit

By default, positioned elements are stacked on top of each other based on where  
they are encountered in the source order, with the last object on the top.
By setting the z-index property you can control the stacking order of positioned  
elements. Items are ordered based on "stacking context".  
The root element forms the initial stacking context, with other stacking contexts  
being created by applying a z-index value other than `auto`.  

Within each stacking context, elements are stacked in this order:

* The background and borders of the element forming the stacking context
* Any child stacked elements with a negative `z-index`
* Elements in normal flow
* Non-positioned floats
* Any child stacked elements with a `z-index` of `zero` or `auto`
* Any child stacked elements with a positive `z-index` value, lowest to highest

---------------------------------------------------------------------------------------
### When are new "local stacking contexts" created?
see:  
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Positioning/Understanding_z_index/The_stacking_context





