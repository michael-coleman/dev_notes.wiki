[Back to home](Home.md) | [php-directory](php.md)

# setting up Debugging with Phpstorm

first make sure [xdebug is setup](xdebug-setup.md)

********

## Tell phpstorm what PHP interpreter you want to use  

* ~~goto **settings** >> **languages and frameworks** >> PHP (top parent level item) >> Select  `...` to browse for interpreter.~~  
* ~~On ubuntu it usually picks up where php binary is located. (you  can check where PHP binary is with `~$ which php`~~
*
* Think its better to 
* Goto "run/debug" menu >> "edit configuration" - as described in this tutorial - [Laracasts - how to DEBUG APPLICATIONS](https://laracasts.com/series/how-to-be-awesome-in-phpstorm/episodes/20)

*************
## Remote bugging with phpstorm
Havent done this with "real" remotes yet, but here are some tips I came across

* You need to either use remote_connect_back as given above (be careful, this means other people can debug your server too while it is enabled) or you specify your IP address (remote_host).  
* have your router forward the Port 9000 (possibly both ways to server and back to you)!
* You need to allow PHPStorm for incoming connections in your Firewall. Either open Port 9000 or the app itself.
* You will need to tell PHPStorm the absolute path of your project on the webserver, if you make an error here (and forget that) you will get a prompt anyway.
* Now Debug your project in PHPStorm while having "Listen for connections" enabled and put a breakpoint into your code.

**************
## Resources
A great tutorial on getting setup with xdebug and phpstorm is laracasts - (as well as other phpstorm stuff)

* [Laracasts - introduction to xdebug and debugging SINGLE SCRIPTS](https://laracasts.com/series/how-to-be-awesome-in-phpstorm/episodes/19)
* [Laracasts - how to DEBUG APPLICATIONS](https://laracasts.com/series/how-to-be-awesome-in-phpstorm/episodes/20)
* [Laracasts - how to be awesome in phpstorm - GENERAL TUTORIAL SERIES](https://laracasts.com/series/how-to-be-awesome-in-phpstorm)