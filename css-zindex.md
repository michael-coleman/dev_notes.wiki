[back to home](Home) | [Back to css](css)

z index
=======

By default **positioned** (i.e. absolute or fixed - I guess relative too?) elements are stacked on top of each other depending on the order in which they appear in the code, with the last elements on the top.  
Each elements z axis position (into/out of the page) is relative to its **initial stacking context**.  
An element even if it has a z index of -1,000,000 will never go further behind its initial stacking context.

### When are new "initial stacking contexts" created?
see:  
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Positioning/Understanding_z_index/The_stacking_context





