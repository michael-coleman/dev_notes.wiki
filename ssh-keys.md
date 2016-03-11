[Back to home](Home) | [Back to security](security)


SSH
======


Create key pair (type = rsa)  
---------------------------------

i.e. If keys don't already exist


    $ ssh-keygen -t rsa

-------------

Getting public key onto remote machine
-------------------------------------------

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
It also sets the permissions so that  cannot see or change those private key files  
**Important** - The files containing the private keys should not be able to be read or changed by other users and programs on your system (obviously).  
Also, in order to further restrict information about the private key files other (potentially malicious) users/processes should not be able to even list out the contents of the `~/.ssh` directory.  
In order to enforce this policy the SSH client won't allow you to use these keys until you apply permissions which are consistent with this 
e.g. correct perms are:

    -rw------- 1 michael michael  802 Nov 25 13:54 authorized_keys

and `~/.ssh` directory cannot be less secure than `755` e.g.

    drwx------ 2 michael michael  4096 Jul 29 00:30 .ssh


----------


Transfer encrypted SSH keys to a new machine
--------------------------------------------

### Cut or copy files over

Simply copy both the public and private key pair (and/or other key pairs) from the original machine to the same location on new machine


    $ ~/.ssh/id_rsa           
    $ ~/.ssh/id_rsa.pub  


Note: My testing shows you only need the private_key to SSH to remote machines (which basically makes sense) but you **obviously need a copy of the public key for uploading to new servers etc**.

### Set permissions on files

As per the section on creating keys from scratch, correct perms are something like:

    -rw------- 1 michael michael  802 Nov 25 13:54 authorized_keys

and `~/.ssh` directory cannot be less secure than `755` e.g.

    drwx------ 2 michael michael  4096 Jul 29 00:30 .ssh


* If the private key was encrypted on the original system (i.e. if it needs to be "unlocked" before the SSH client can use it) you can still just go ahead and connect to the remote, e.g. `ssh user@remote` - the client will simply ask you for the original password at the time of connection.


-----------

SSH agent
-----------

Its not obvious from `man ssh-agent` what or why SSH agent is necessary, i.e. why can't SSH client just read the private keys from `~/.ssh/id_rsa` directly?  
So then the question is, what does `ssh-agent` do?, 

### `ssh-agent` holds the decrypted versions of private keys
confirmed by testing

If a private key had not been loaded into `ssh-agent` or you removed the identity with `ssh-add -D` (this actually removes ALL identities) then you 

* **will have to provide the password to unlock/use the key**

Once a private key has been **added to the ssh-agent**, then 

* you **don't need to provide the password** to use the key/identity (to SSH somewhere).

So then HOW would you add a key to `ssh-agent` so you don't need to use a password when SSH'ing? 
I believe all you need to do is simply try and SSH somewhere - most of the time SSH will find an 
private key and prompt for you for your password, this will be remembered by `ssh-agent`

### `ssh-agent` also seems to make the unlocked private key/s available to other applications on the system
not confirmed or tested, this is just what the man pages say

### list all identities loaded into `ssh-agent`

If you want to list the keys/identities managed by `ssh-agent`.  

    ssh-add -l


-----------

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

------

## How to kill and unreponsive SSH session

* `ENTER`, `~`, `.`
* source - <http://blog.infertux.com/2012/12/20/properly-close-a-frozen-ssh-session/>