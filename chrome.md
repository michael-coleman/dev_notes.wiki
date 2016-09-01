[Back to home](Home)

# Chrome - dev tools

------------------------------------------------------------------------------------
Official Documentation
----------------------

* Chrome Dev Tools docs - <https://developer.chrome.com/devtools>

------------------------------------------------------------------------------------
How to edit javascript in the same way you could edit HTML and CSS in dev tools
-------------------------------------------------------------------------------

* [How to edit javascript in the same way you could edit HTML and CSS in dev tools](chrome-dev-edit-js)



---------------------------------------------------------------------------------
Delete cookies for a particular website
---------------------------------------

* [Delete cookies for a particular website](chrome-delete-site-cookies)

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
