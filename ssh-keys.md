[Back to home](Home.md)

## How to setup ssh keys for remote login

### Create key pair

In order to perform 2 way auth, need to generate these files and encrypted keys inside (only need to create if they havent been created already): `id_rsa` (identity) and `id_rsa.pub` (public key)

Check to see if key pair already exists inside directory
````
$ ~/.shh/
````

if it doesnt already exist  - Create key pair (type = rsa)

```` bash
$ ssh-keygen -t rsa
````
### Getting public key onto remote machine - for direct ssh (shell sessions)

if remote machine is linux use:
````
$ ssh-copy-id -p port username@ipaddress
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
