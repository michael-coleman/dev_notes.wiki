[Back to home](Home.md) | [Back to javascript](javascript.md)

# DOM

*******

##Events

### Big Picture Concepts

In the javascript DOM environment, the browser is watching for certain pre-defined actions that are of interest to JS developers or the browser. (These are mostly related to user interactions, e.g. key presses, mouse moves, clicks , focus in/out etc.)
When these special activities occur, the browser (basically) broadcasts the occurrence to **all DOM elements along the DOM tree path** of the element which experienced the action/activity, i.e. the event is not simply constrained to the elements which had the event listener attached.
By default, i.e. (capture argument of `addEventListener` is set to `false`) the browser will begin the "broadcast" by,  starting at the element which experienced the action (which may be nested more deeply than the element which has the event listener attached), and then checking to see if the element has an event listener attached, if so, it will call the event listener and pass it an event object. the event object will be specific to that element and of course to that event itself. 
The browser interpreter will do the same thing with this `Target`'s parent nodes, and therefore "bubbling" the event upwards toward the top of the DOM tree. 


* Introduction to event bubbling - <https://www.youtube.com/watch?v=lxlRQV04AMg>
* `addEventListener` method signature (e.g. what does the third argument mean?) - <https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener>

#### What is the difference between the actual element that the event happened on, and the element which had an event listener attached?

from this SO answer - <http://stackoverflow.com/a/10086501/4668401>

> target = element that triggered event; currentTarget = element that listens to event.


#### Introduction to `event.target` and `event.currentTarget`

*  <https://www.youtube.com/watch?v=622BbW9AoBQ>  
    * the real crux isnt really until - <https://youtu.be/622BbW9AoBQ?t=12m7s>

To understand Praveens video, you need to recognise that:

* he has registered **3** event handlers, so that when he 
* clicks on third innermost div @12m34s into the video - * to fire the event*
* which (I think) means, the first element in the bubble path - to 
* each block of output in the console, is related to 3 independent and separately scoped functions (specifically event handler functions) - and *3 separate event object instances*, in other words each `event` argument object will be a unique instance containing properties specific to the element upon which the eventlistener was registered 
