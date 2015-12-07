[Back to home](Home.md) | [Back to vim](vim.md)

# Dbext and SQL completion

-----------

### Adhoc connect to a DB

Note: this only applies for the current buffer

`<Leader>sbp or :DBPromptForBufferParameters` - hint: *specify buffer parameters*
Prompts


* 

It seems its possible to register "profiles" by making an entry like this in `~/.vimrc`
```
let g:dbext_default_profile_mysql_local = 'type=MYSQL:user=root:passwd=whatever:dbname=mysql:extra=-t' 
```
