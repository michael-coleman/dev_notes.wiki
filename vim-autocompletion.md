[back to home](Home.md) | [Back to vim](vim.md)

# Insert mode completion (autocompletion)

******

## Autocomplete

e.g. `i_ctrl-x_ctrl_p`

******

## popupmenu and context aware autocomplete

### dealing with the popup menu so you can retain the context aware complete
When you get a popup menu with options

* `ctrl + n` - no to the selection?- lets you reject the current selection **and cycle to the next selection**  
NOTE: the fastest way to continue grabbing words using context aware autocomplete is to cycle through words by `ctrl + n` rejecting - then when correct item selected - simply go straight to another `ctrl + x`,`ctrl + p`  - as it seems once a selected word is in place it remains there as you move to another autocomplete - even though you havent technically "selected" the word
* `ctrl + y` - yes to the selection? - accepts the current selection **without inserting a newline - like `enter does`** - after this you can continue with context aware autocomplete
* `Ctrl+E` to cancel the menu and leave your text as it was before you invoked it.

* source <http://unix.stackexchange.com/questions/162528/select-an-item-in-vim-autocomplete-list-without-inserting-line-break>

******

## File autocompletion

`ctrl + x`, `ctrl + f` - For file autocomplete to find matches your partial match text needs to be aligned to the shells working directory

