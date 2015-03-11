[Back to home](Home.md) | [php-directory](php.md)

# setting up debugging on Phpstorm - using xdebug

first make sure [xdebug package/module is loaded into php engine](xdebug-setup.md)

********

## Tell phpstorm what PHP interpreter you want to use  

* ~~goto **settings** >> **languages and frameworks** >> PHP (top parent level item) >> Select  `...` to browse for interpreter.~~  
* ~~On ubuntu it usually picks up where php binary is located. (you  can check where PHP binary is with `~$ which php`~~
### Think its better to 
* Goto "run/debug" menu >> "edit configuration"
* Click `+` to add a new **PHP application** configuration
* **Note** will have Select the server to be used - (that has xdebug module loaded) 
    * **Select server**
    * Click `...` to select server
    * `+` - from top left corner
    * Give it a name that will make it easy to distinguish from other run configs (Karma, protractor etc)
    * In the `Host` field enter the host for the server  typically `localhost` port: `80`
* **Back in "run / debug" screen** 
* give run/debug config a name - that will distinguish it from karma, phpunit and other run/debug configs
* specify the **start URL** this will typically be the folder relative to the `host` e.g.  
`03_my_projects/QuoteNOW` 

as described in this tutorial - [Laracasts - how to DEBUG APPLICATIONS](https://laracasts.com/series/how-to-be-awesome-in-phpstorm/episodes/20)

**************
## Questions  

* Q. What is the "server" that phpstorm is referring to in the "configure server" window?  
* (Likely answer ) Thinks its just the local PHP server (what else could it be?)  as per the image below

![](http://xdebug.org/images/docs/dbgp-setup.gif)

*******

## Resources
A great tutorial on getting setup with xdebug and phpstorm is laracasts - (as well as other phpstorm stuff)

* [Laracasts - introduction to xdebug and debugging SINGLE SCRIPTS](https://laracasts.com/series/how-to-be-awesome-in-phpstorm/episodes/19)
* [Laracasts - how to DEBUG APPLICATIONS](https://laracasts.com/series/how-to-be-awesome-in-phpstorm/episodes/20)
* [Laracasts - how to be awesome in phpstorm - GENERAL TUTORIAL SERIES](https://laracasts.com/series/how-to-be-awesome-in-phpstorm)