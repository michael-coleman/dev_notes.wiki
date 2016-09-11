[Back to home](Home)

GIMP
====

GIMP Troubleshooting guide
---------------------------

* <http://gimpforums.com/thread-when-suddenly-nothing-seems-to-work-anymore>
* **reset tool setting you have changed**  
In that case `click the "configure this tab" left facing icon`, on the top right  
of of the tools tab/panel, then `hover over tool reset` option  and `click reset  
tool options`  
as per this photoadvanced screencast - <https://www.youtube.com/watch?v=18Kx9k66coY>
* **Reset the layouts of the docks and dockable dialogues**  
    * goto `edit` > `preferences` > `window management` then 
        * **click** `Reset Saved Window Positions to Default Values`

-----------------------------------------------------------------------------------

Using brushes
--------------

When using the brush:

* the brush only seems to work within a selected area - it also seems to work when "none" is selected as well

------

## Basic copy and paste

* see photoadvanced tut - <https://www.youtube.com/watch?v=18Kx9k66coY>

Making sure that once you have pasted and have the floating layer, you **only move by either "pick active layer" or, if using "pick a layer or guide" you make sure your cursor is positioned directly on content/pixels** 


------

## Clone tool

### Setup: The following needs to be done prior to using this tool

* **Make a selection which captures the area you want to edit**  
Like many other tools the clone tool only seems to work **inside an actual selection**
* make sure tool settings are correct e.g. image for the source (by default these seem to be fine)

### Usage

* You need to first capture the area you want to clone  
until you do this you will get the little "blocked" (circle with an icon) symbol.
I think you do this with `ctrl` key
* then just paint as needed
* "Photoadvanced" demonstration  - <https://www.youtube.com/watch?v=vgtjim83rgU>


--------------------------------------------------------------------------------
view
----

### How to hide the sidebars (preview image without tools etc)

the shortcut key for this is `TAB`, BUT it only works if the "canvas"/image has focus,
 if any other part if GIMP's UI has focus, e.g. tools, `TAB` will only cause the 
selection cursor to move from one control to the next.

* Good dicussion on this - <https://www.reddit.com/r/GIMP/comments/3wpkt9/keyboard_focus/>

-------------------------------------------------------------------------------
Managing Focus 
--------------
i.e. context or what GIMP context/component will apply subsequent commands to

#### How do I switch focus to the canvas, without having to perform an action?
e.g. without selecting, zooming etc  
From - <https://www.reddit.com/r/GIMP/comments/3wpkt9/keyboard_focus/>  

> **Esc** will give focus back to the canvas

-------------------------------------------------------------------------------
Using Guides
-------------

You can create guides at any **BUT** to move or remove a guide (by  
dragging off side of window) you need to have the `move` tool selected first.

![](http://www.gimpchat.com/files/53_move-guidelines.png)

* reference - <http://gimpchat.com/viewtopic.php?f=8&t=6912>

--------------------------------------------------------------------------------
Layer Masks
------------

From beginning GIMP by Akanna Peck

> To the right of the layer preview is the Layer mask preview (if there is a layer
mask).  
A mask controls which part of the layer is visible. Most layers don't have masks,  
but when a mask does exist, wherever it is white, the layer is visible. Where the  
mask is black, the layer will be invisible (transparent) even if that part of the
layer has something in it.