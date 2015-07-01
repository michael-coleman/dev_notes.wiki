[back to home](Home.md) | [Back to vim](vim.md)

# Insert mode completion (autocompletion)

******

## Autocomplete

e.g. `i_ctrl-x_ctrl_p`

******

## popupmenu

### dealing with the popup menu so you can retain the context aware complete
When you get a popup menu with options

* `ctrl + n` - no to the selection?- lets you reject the current selection
* `ctrl + y` - yes to the selection? - accepts the current selection **without inserting a newline - like `enter does`** - after this you can continue with context aware autocomplete
* `Ctrl+E` to cancel the menu and leave your text as it was before you invoked it.

* source <http://unix.stackexchange.com/questions/162528/select-an-item-in-vim-autocomplete-list-without-inserting-line-break>
