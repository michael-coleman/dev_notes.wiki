[Back to home](Home) | [Back to rsync](rsync)

How to exclude directories
===========================

If you had web project and you didnt want to include the `tmp` folders, e.g. with simple invoices, this command nicely leaves all the file and folders underneath the `/tmp` folder, but leaves the `tmp` folder itself.
```
rsync -a --exclude 'tmp/*' 06_simple_invoices_prod /tmp/mikes/
```
If you wanted to exclude the `tmp` directory itself as well as everything underneath it, this works:
(Note that the `/` is used on the end of `tmp` e.g. `--exclude 'tmp/'` according to the rsync man page this is significant as it tells rsync it is a directory, especially because this particular command is not "anchored" with a prefixed `/`. I think this may mean that anytime the string "tmp" appears **anywhere** in a path - that file/path is excluded)
```
rsync -a --exclude 'tmp/' 06_simple_invoices_prod /tmp/mikes/
```
Notes on relative paths of `--exclude` option - <http://askubuntu.com/questions/349613/how-to-exclude-a-folder-from-rsync> 

Sources

* Exclude example using a file containing a list of excludes - <http://askubuntu.com/questions/349613/how-to-exclude-a-folder-from-rsync>
* <http://www.thegeekstuff.com/2011/01/rsync-exclude-files-and-folders/>

