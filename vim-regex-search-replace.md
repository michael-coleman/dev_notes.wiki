[Back to home](Home.md) | [Back to vim](vim.md)

## vim-regex-search-replace

------


As per this tutorial - <https://youtu.be/FqphRxOPuF8?t=1m53s> (forwarded to relevant section)  
note: vim search and replace uses **regular expressions**

* `s` substitute
* `%` means "applies to the whole file" (I think)
* `g` global - check all instances - as per normal regular expression
* `c` check/confirm that you do want to perform replace
```
:%s/<string-to-find>/<string-to-replace-with>/gc
```
