[back to home](Home.md)

# Javascript

******

## Resources

* Oreilly - Javascript the definitive guide, by David Flanagan **2002** - <http://docstore.mik.ua/orelly/webprog/jscript/index.htm>
* Douglas Crockford the good parts - free PDF download - <https://www.google.com/search?q=douglas+crockford+javascript+the+good+parts+pdf+download>


******

## DOM manipulation

* [DOM](dom.md)

### Events

#### Big Picture Concepts

In the javascript DOM environment, the browser is watching for certain pre-defined actions that are of interest to JS developers or the browser. (These are mostly related to user interactions, e.g. key presses, mouse moves, clicks , focus in/out etc.)
When these special activities occur, the browser broadcasts the occurrence to DOM elements along the DOM tree path of the element which experienced the action/activity.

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
* clicks on third innermost div @12m34s into the video - he has now *fired the event*
* which (I think) means, the first element in the bubble path - to 