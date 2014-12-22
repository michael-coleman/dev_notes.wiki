[Back to home](Home.md) | [design home](design.md)

# Design and styling

*******

## Mikes design and styling guide

In the past I have had the following problems with web design

* **Reproducing the design on new web pages**
i.e. Taking a design (typically that has come from a pre-built template) and applying it to new elements as they are being created on new pages or page templates.  
.  

* **Using CSS as it was intended** - i.e. creating a series of style rules in *one* location/stylesheet and then re-using those "main" style rules on new element and/or existing elements in other areas of the website.
benefit of this being:
       - **Ability to Reuse your work** i.e. you spent all this time getting a certain element to look right etc. you dont want to have to go through all that again each time you create a new similar element.
     - **Saves time on updates** i.e. a particular global style rule can changed in one place and then many elements across the website can be updated.
    - **Consistancy** - using the same style rule across multiple elements will ensure the look the same
   
## Why haven't I been able to do this in the past?
I think the main problems I have had is the fact that multiple aspects need to be reconciled - I believe in advance - in order to be able to modify the style/design of existing elements/pages and to be able to create new content and incorporate the design into the new elements.  
I think these main problems have been related to:

## 1. Not understanding of the overall Organisation of the CSS rules and relationships to the HTML elements in order that I can know how they will behave in the bigger picture of the website. And be able to do it within a tolerable degree of difficulty/time.
e.g.

* If I say, modify the `padding` of a `H2` element that is used in a side bar - and I try to do it "properly" by modifying the  `padding` property of a global style rule
    - Where else will the style rule be applied - where else has the author applied the rule - yes I could look at the various other pages of the website and see if anything is "crazy" out of whack after I changed rules - but there may be elements that were using the rule and therefore effected - but I couldn't identify them because the change to them was unnoticeable. I could `grep -nr` search for instances of the rule - but knowing I would really need to do this for every page across the site - this becomes possible - but as per above, I need to be able to make changes *within a tolerable degree of difficulty/time*

## Reconciling the relationship between the style rules/properties that have been defined on the Parent level elements, any **multiple** or **nested** selector rules.

## 2. Not having a series of pre-defined **components** -
 that is **CSS and HTML combinations** that are "hooked in" with the global stylesheet , whereby it is known in advance - the result the combination will provide, and therefore they can be used to produce an item on a page - that has the desired styling AND is hooked into the global style sheet

### ** Solution - either create or use an existing "style guide"**
This is where all the components have been laid out and organised into components which

* are made up of html element and css rules combinations to create components that achieve the desired design  
.
* A set of rules about how these components need to be used e.g.
The rules contained within the specific components alone may not have all the style rules necessary to achieve a desired design, they may assume/require that the component be placed inside a parent element/s (category - "layout")- and that the parents will supply the rules which then provide a complete set to achieve the style.  
These rules then need to be defined, either informally (in the designers mind or notes) or in a formalised style guide e.g.  
.
    * [mapbox style guide](https://www.mapbox.com/base/html/)
    * [Bootstrap system](http://getbootstrap.com)
    * [lonely planet styleguide](http://rizzo.lonelyplanet.com/styleguide/design-elements/colours)
    * [web field manual](http://webfieldmanual.com/#best-practices)

A balance will need to be made about whether or not a component should inherit rules - which is elegant/minimal - or simply define a full set of its own rules.

## Learn the issues etc, by styling a significant website myself

I think the highest level of web design skill is the ability to be able to understand and then modify and extend other peoples designs, whilst at the same time, using their existing components and having your work integrate with their stylesheets.  
However before you can understand other peoples, foreign design/stylesheet structures, I believe you need to be able to at least

* Create a design/theme yourself, from scratch - to be able to know the relevant issues. i.e. If you cant properly design a site when you have all the freedom to organise and so things the way you want, then you definitely wont be able to understand other peoples foreign, and often disorganised style structures.

 



