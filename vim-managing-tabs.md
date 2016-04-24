[Back to home](Home) | [Back to vim](vim)

Vim Tabs (screen tabs - not indentation)
========================================

Opening tabs
-------------

new tab
```
:tabnew
```

edit a file in a new tab
```
:tabe <file>
```

-----------------------------------------------------------------------------------

Navigate between tabs:
-----------------------

either use 

* `[ctrl] + <pg up>` 
* `[ctrl] + <pg down>`  
or
 
* `gt` (or `:tabn`) to go to next tab
* `gT` (or `:tabp` or `:tabN`) to go to previous tab
* `#gt` (or `:tabn #`) to go to #th tab
* `:tabr` to go to first tab
* `:tabl` to go to last tab
* `:tabm` to move the current tab to the last position
* `:tabm #` to move the current tab to the #th position - **Note: order is 0 indexed**
