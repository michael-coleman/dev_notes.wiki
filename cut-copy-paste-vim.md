[Back to home](Home.md) | [Back to vim](vim.md)

## cut-copy-paste-vim

******

Select all 
`g` `g` `"` `+` `y` `G` - on keyboard is `g` , `g`, `shift + '`, `shift + =`, `y`, `shift + g`

******

## duplicate a line 
- <http://stackoverflow.com/questions/73319/duplicate-a-whole-line-in-vim>  
go to line to be duped:`yyp`

******

## Registers

Note: in normal mode, hitting `"` tells vim "*the next key is a register*".  


#### To load a visual selection into a register

* go into visual mode `v`, make your selection, `"`(inform vim you want to reference a register), `<register letter>`,`y` to yank into the `<register letter>` register.
To then paste that register.

* from inside `insert` mode - `ctrl + r`, `<register letter>`
* from inside `normal` mode - `"`, `<register_letter>`, `p`

#### highlight some text in visual mode, than replace (paste) with text **from a register**
similar to above

* go into visual mode `v`, make your selection, `"`(inform vim you want to reference a register), `<register letter>`,`p` to replace with text from `<register letter>`.
 
#### List of some special registers

```
"	the default register
%	the current file name
#	the alternate file name
*	the clipboard contents (X11: primary selection)
+	the clipboard contents
/	the last search pattern
:	the last command-line
.	the last inserted text
-	the last small (less than a line) delete
``` 
e.g. to paste from the "default" register  
(from `insert` mode) 

* `ctrl + r`, `"` or
* `ctr + r`, `0`

or from inside `normal` mode (you probably wouldnt want to do this easier to just hit `p`, but useful for understanding registers)

* `"`,`0` or `"` for default register, `p`

