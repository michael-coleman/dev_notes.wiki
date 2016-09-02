[Back to home](Home) | [Back to chrome dev tools](chrome)

How to find the code which handles an event
===========================================

There seems to be 2 or 3 basic mechanisms to find the javascript which runs when 
an event listener is attached to a DOM element.  

### 1. using the `Event listener` tab in the secondary panel, within the `Elements`
top level tab. i.e.

```
    +--------+-----------------+-----------------+------------+
    | Styles | Event Listeners | DOM Breakpoints | Properties |
    +--------+-----------------+-----------------+------------+------------
               ^^^^^^^^^^^^^^^
```

* Answer based on using the `Event Listener` tab - <http://stackoverflow.com/a/10262969/4668401>

> You can have a look at the "Event Listeners" panel in Chrome, it has detailed information about each listener attached to an element.

* Answer based on both the `Event Listener` tab and also by setting a breakpoint, as described
below - <http://stackoverflow.com/a/7338319/4668401>

### 2. Setting an "Event Listener Breakpoints" in the debugger from within the `Sources` top level tab.  
Essentially this involves 

* Select `Sources` top level tab
* Reveal the the debugger panel  
(Sometimes this needs to be revealed by clicking this: ![](http://i.imgur.com/53u06In.png)
* Open `Event Listener Breakpoints` 
    * Select `mouse` or whatever group
        * Select `onclick` or `mouseover` whatever event type

* <http://stackoverflow.com/questions/23472334/how-to-find-what-code-is-run-by-a-button-element-in-chrome-using-developer-tools>

### 3. Browse to the element in the `Elements` panel, then access using `Event Listener`

* <http://stackoverflow.com/a/25236337/4668401>

From the above SO link:

> You can also use Chrome's inspector to find attached events another way, as follows: 
> 
>  1. Right click on the element to inspect, or find it in the 'Elements' pane.
>  2. Then in the 'Event Listeners' tab/pane, expand the event (eg 'click')
>  3. Expand the various sub-nodes to find the one you want, and then look for where the 'handler' sub-node is.
>  4. Right click the word 'function', and then click 'Show function definition'
> 
> This will take you to where the handler was defined

