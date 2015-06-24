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

 