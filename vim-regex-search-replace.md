[Back to home](Home) | [Back to vim](vim)

search-replace
==============

Buffer wide find and replace (substitute)
-----------------------------------------

As per this tutorial - <https://youtu.be/FqphRxOPuF8?t=1m53s> (forwarded to relevant section)  
note: vim search and replace uses **regular expressions**

* `s` substitute
* `%` means "applies to the whole file" (I think)
* `g` global - check all instances - as per normal regular expression
* `c` check/confirm that you do want to perform replace

```
:%s/<string-to-find>/<string-to-replace-with>/gc
``` 

---------------------------------------------------------------------------
Project wide/multi-file find and replace
----------------------------------------

* good explanation - <http://media.vimcasts.org/videos/45/project_substitute.ogv>
    * there is also a copy of this on my local videos

#### Using argslist

* To establish argslist, see [vim arglist](vim-arglist)

Note. for me the search expression seems to be case-insensitive, most likely
because I have `set nocase` or `set ignorecase` or whatever set in `~/.vimrc`

    :argdo %s/..../..../gce | update

* `e`	 No error if the pattern is not found.
* `|`	 Separator between commands.
* `update` Save (write file only if changes were made).

Alternatively could run update separately

    :argdo update

* resource - <http://vim.wikia.com/wiki/Search_and_replace_in_multiple_buffers>

