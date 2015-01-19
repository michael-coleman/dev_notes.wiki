[Back to home](Home.md) | [Back to PHP](php.md)

# xdebug-remote-debugging (Of physically remote machines)

*************
## Remote bugging with phpstorm
Havent done this with "real" remotes yet, but here are some tips I came across

* You need to either use remote_connect_back as given above (be careful, this means other people can debug your server too while it is enabled) or you specify your IP address (remote_host).  
* have your router forward the Port 9000 (possibly both ways to server and back to you)!
* You need to allow PHPStorm for incoming connections in your Firewall. Either open Port 9000 or the app itself.
* You will need to tell PHPStorm the absolute path of your project on the webserver, if you make an error here (and forget that) you will get a prompt anyway.
* Now Debug your project in PHPStorm while having "Listen for connections" enabled and put a breakpoint into your code.
