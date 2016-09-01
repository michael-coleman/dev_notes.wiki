[Back to home](Home)

# Chrome - dev tools

------

* Chrome Dev Tools docs - <https://developer.chrome.com/devtools>

------

## How to edit javascript in the same way you could edit HTML and CSS in dev tools

* MY SO question - <http://stackoverflow.com/questions/30744802/how-can-i-recompile-and-update-javascript-in-chrome-dev-tools> 
* Another potential answer - <https://community.sugarcrm.com/sugarcrm/topics/testing_changes_in_js_is_excruciatingly_slow_is_there_a_workaround_to_repair_rebuild>

I seem to have found a way to get this to work, first need to check the following items:

1. **Make sure the block of js you are trying to edit actually would be interpreted by the browser**  
i.e. make sure:  
    * file is not a precompiled - and unused - js  file that the browser detected and is displaying in the "source" tabs
    * execution flow is actually going to run into the js you are looking at , especially if you are editing a block of code which will be called by some framework -where you dont understand how, when or even  *if* the code is called.
2. **It seems you need the ability to save to disk.**  
Not sure why this is, but it seems once you edit the source maybe chrome runs from your saved file. *more detail on this in the steps below*.
3. Make sure you are not using chromes "pretty print" version of a file - I suspect this wont allow "on the fly" JS changes.
4. You need to have set a break point - **before you do anything else**
.  
#### So once you are good with the above, heres what worked for me
Note: you have to make these changes in this order

1. **save a local copy of the JS file**  
right click on the white space somewhere in the JS file - that is opened in "sources" tab.  
click `save as` and specify somewhere that chrome has write access to (I tested with /tmp/mikes).  
(Technically this step is a bit redundant as the moment you reload the browser in  the following steps, any changes you made here are lost, but I found its better to perform this step first, because if there is a problem saving the file, its better to discover the problem now, as opposed to during debug mode)
2. set a breakpoint at a point in the script **before** your code edits.  
3. **Reload** the page - so that debugger stops at your breakpoint.  
4. go and **make your edits**
5. **save the file locally** `ctrl + s`
6. **click resume** to release the debugger

Your code should now be run on the page.  
Note: In the past I have had a message "update and recompilation succeeded" - this method does not cause that message to be displayed, but it gets the job done - i.e. it runs your edited JS!  

---------------------------------------------------------------------------------
Delete cookies for a particular website
---------------------------------------

* <https://techhelpkb.com/delete-cookies-in-chrome/>

Basically goto

* `Settings`
* Click `Show advanced settings…` link.  
The Settings will expand to display the **Privacy** section.
* Click the `Content settings...`
* locate the Cookies section. Click the `All cookies and site data…`
* A **Content settings** modal will launch
* click into `all cookies and site data`

--------------------------------------------------------------------------------
Disable cache (while dev tools is open)
---------------------------------------

Option is located in the settings for dev tools itself.

* <http://www.technipages.com/google-chrome-how-to-completely-disable-cache>
* general dev discussion on disabling chrome cache - <http://stackoverflow.com/questions/5690269/disabling-chrome-cache-for-website-development> 

--------------------------------------------------------------------------------
how-to-find-what-code-is-run-by-a-button-element-in-chrome-using-developer-tools
--------------------------------------------------------------------------------

There seems to be 2 basic mechanisms to find the javascript which runs when 
an event listener is attached to a DOM element.  

### 1. using the `Event listener` tab in the secondary panel, within the `Elements`
top level tab. i.e.

```
    +--------+-----------------+-----------------+------------+
    | Styles | Event Listeners | DOM Breakpoints | Properties |
    +--------+-----------------+-----------------+------------+------------
               ^^^^^^^^^^^^^^^
```

* <http://stackoverflow.com/a/7338319/4668401>
* <http://stackoverflow.com/a/10262969/4668401>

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

--------------------------------------------------------------------------------
Searching
---------

Search everything:
Shortcut key

    Ctrl + Shift + f 

or click `Esc` to open the "drawer" and then select the `search` tab, you may need
to open the `...` in the top left corner to get to the `search` tab.
