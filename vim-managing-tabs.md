[Back to home](Home.md) | [Back to vim](vim.md)

# Using Tabs (screen tabs - not indentation)

------

## Opening tabs 

new tab
```
:tabnew
```

edit a file in a new tab
```
:tabe <file>
```

launch vim (from a command prompt - not inside vim itself) open **all** files in a directory with many tabs
```
$ vim -p *
```
launch vim (from a command prompt) **mulitple specified** files in a directory with many tabs
```
$ vim -p <file1> <file2> <file3> <file4> ....
```

------

## Navigate between tabs:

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
