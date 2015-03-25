[Back to home](Home.md)

# Phpstorm

***********
#### Issue: getting phpstorm to recognise correct paths for HTML/CSS/JS files when the calling element, e.g. `<link href="..">`etc is located in a php templating file

I believe this is achieved by marking a directory as a "resources root"
possible solution (using phpstorm 8)  

* goto *settings*
* *project:<current project>*
* *directories*

Then try tagging a directory as a "resource root" - I havent done this so it may take some playing around.
