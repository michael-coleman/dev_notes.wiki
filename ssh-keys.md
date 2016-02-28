[Back to home](Home.md) | [Back to security](security.md)

SSH
======

Transfer existing - encrypted SSH keys from one machine/install to another

Simply copy both the public and private keys from the original machine

e.g. copy these (and/or other identities) to the same location on new machine
````
$ ~/.ssh/id_rsa           
$ ~/.ssh/id_rsa.pub  
````

Note: My testing shows you only need the private_key to SSH to remote machines (which basically makes sense) but you **obviously need a copy of the public key for uploading to new servers etc**.

------------

### SSH Known hosts

I believe this is the SSH equivalent to a certificate with HTTPS - its a way of proving the identity of the remote host  

Contents of `~/.ssh/known_hosts` matters as well   

**WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!** problems  
e.g. if you get errors see "troubleshooting section below"


-----------

Create key pair (type = rsa)  
---------------------------------

i.e. If keys dont already exist


    $ ssh-keygen -t rsa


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