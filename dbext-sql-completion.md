[Back to home](Home.md) | [Back to vim](vim.md)

# Dbext and SQL completion

-----------

### connect to a DB

Note: Connections only apply per buffer

`<Leader>sbp or :DBPromptForBufferParameters` - hint: *specify buffer parameters*

Follow Prompts, more info about this process here - <http://vim.1045645.n5.nabble.com/dbext-amp-mysql-td1163523.html>

It seems its possible to register "profiles" by making an entry like this in `~/.vimrc`
```
let g:dbext_default_profile_<your profile name> = 'type=MYSQL:user=root:passwd=whatever:dbname=mysql:extra=-t' 
```

Any defined profiles then become available if use `<Leader>sbp`

-------------

## Reload dbext cache if DB schema changes 

from `:h sql-completion-maps`
```
    <C-C>R
<	- This maps removes all cached items and forces the SQL completion
	  to regenerate the list of items.
```
