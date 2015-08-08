[Back to home](Home.md) | [Back to security](security.md)

# SSH

******

## How to setup ssh keys for remote login

### Basic Premise/Overview of SSH keys

You have a key-pair.  

* **public key** - is uploaded to server you want to communicate/authenticate against. (*public* means can be posted on twitter and shared with all the world (crooks included).  
* **private key** - lives on your computer and must be carefully protected.
* **You** and the `ssh-keygen` program on your machine is responsible for creating the key pair
* I believe/suspect you can re-use the same key pair on multiple remote machines.  So if you already have an existing public/private key on your local machine - you can copy the public key to many remote  machines and connect using the corresponding private key.  
Apparently you can even connect to those remote machines from other remote machines, e.g. you could connect to a server from your  home computer, your work computer and a friends computer.
* What you often **can't** do though is connect to multiple accounts, e.g. github with the same key pair. 

**************

## Technical process

## Create key pair

Required end result: keys need to be located inside these path+files:

````
$ ~/.ssh/id_rsa            // private key (identity) 
and also
$ ~/.ssh/id_rsa.pub     //  (public key)
````
* I'm assuming the file pathname obviously matters - particularly for private key - as `openssh-client` must - by default - read keys in and out of here.  
The public key's location , may or may not matter , not sure. 

### SSH Known hosts
I believe this file - as the name implies - tells `ssh-client` what remote hosts/machines, you know and trust.  
Contents of `~/.ssh/known_hosts` matters as well   

**WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!** problems  
e.g. if you get errors see "troubleshooting section below"

## If keys dont already exist  - Create key pair (type = rsa)

```` bash
$ ssh-keygen -t rsa
````
### Getting public key onto remote machine - for direct ssh (shell sessions)
The following commands are run from your local machine

if remote machine is linux use:
````
$ ssh-copy-id -p port <remote-username>@<remote-ipaddress>
````
and follow prompt.  
What this command will do is secure copy i.e. 
````
scp -P port source_file_path username@ipaddress:destination_path
```` 

 `id_rsa.pub` over to the target server and place in
````
$ ~/.ssh/
````
it will also **rename** `id_rsa.pub` to `authorized_keys` so you end up with 
````
$ ~/.ssh/authorized_keys
````
on remote machine.  
It also sets the permissions which is **critical** i.e. `authorized_keys` file must be no less secure than
````
-rw------- 1 michael michael  802 Nov 25 13:54 authorized_keys
````
and `.ssh` directory cannot be less secure than `755` e.g.
````
drwx------ 2 michael michael  4096 Jul 29 00:30 .ssh
````

**************
## Known hosts

I seems a remote computer identifies itself to `ssh-client` by  both its IP address and its RSA key (something like
c3:ff:6a:ec:10:f9:4f:91:a5:08:51:ac:db:29:cc:2c).  
If one of these changes, for example if you destroyed a droplet, then created a new one, which received the original IP address you would receive an error like this:

```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that the RSA host key has just been changed.
The fingerprint for the RSA key sent by the remote host is
c3:ff:6a:ec:10:f9:4f:91:a5:08:51:ac:db:29:cc:2c.
```

If you are happy that this change in host key is legitimate then you can go ahead and remove the old keys which are stored in your known_hosts file. This is done using the ssh-keygen command.

    ssh-keygen -R <server-ip-address>


For more details see  this ** ssh guide** - <http://computing.help.inf.ed.ac.uk/using-ssh-linux>

******

## How to kill and unreponsive SSH session

```
ENTER, ~, .
```

* source - <http://blog.infertux.com/2012/12/20/properly-close-a-frozen-ssh-session/>