[Back to home](Home.md)

# Phpstorm

***********
### Issue: getting phpstorm to recognise correct paths for "linked" HTML/CSS/JS files
e.g. when the calling element `<link href="..">`etc is located in a php templating file or any location phpstorm is unable to detect because of "unnatural" situation - e.g. less compiler

I believe this is achieved by marking a directory as a "resources root"
possible solution (using phpstorm 8)  

* goto *settings*
* *project:<current project>*
* *directories*

Then try tagging a directory as a "resource root" - I havent done this so it may take some playing around.

***********
## Change the syntax highlight colouring for filetypes

Go into settings 

> File > Settings

There you can select how your code is formatted wrapped etc.

For colors go to:

> Preferences > Editor (under IDE settings) > Colors & Fonts

There you can play around with colors, highlighting, background, fonts etc 