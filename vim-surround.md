[Back to Home](Home.md) | [Back to vim](vim.md)

# Vim surround

------

Note: for surrounding patterns using core vim, see [useful core vim combo's](vim.md)

------
* Jeffrey Way video introduction - <https://www.youtube.com/watch?v=5HF4jSyPpvs>

Jeffrey way video covers a few things, *except* basic usage is :
need to use `S` (capital S) - where he uses `s`, as well as a few other issues - where in many cases `s` or
 `S` is substitute (im assumuing the difference is because hes on a mac)

### .

### add surrounding characters
 
* (starting from normal mode)
* `v` select text to surround, `S` (capital S) to tell vim surround - what comes next is the thing you want to surround the subject with

### .

### change surrounding characters - when it is a long sequence of words

from normal mode, just put the cursor anywhere inside the surrounding characters `"...."`, `[...]`, `{....}` etc and vim-surround will recognise its a situation where characters are being surrounded, then

* `cs` (hint: "change surrounding"), `<surrounding character you want to change>`, then `<new surrounding character>`

### .

### delete (existing) surrounding characters
as above, just put the cursor anywhere inside the surrounding characters

* `ds` (hint: "delete surrounding"), `<surrounding character you want to change>`, then `<new surrounding character>`

### .

### surrounding tags

note: to select a block and its surrounding tag prior to running `cst` or `dst`, you need to 

* be in normal mode, and either
    * position cursor on the same line as the tag you want to change, or 
    * position cursor on the inner text content thats surrounded by the tag you want to edit.
* `cst` - change surrounding tag
* `dst` - delete surrounding tag

