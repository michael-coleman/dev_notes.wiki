[Back to home](Home.md)

# NPM

******

#### Installing NPM itself

I believe NPM itself is installed as part of the nodejs package. also NPM itself is a nodejs script e.g.
```
$ type -a npm
npm is /usr/bin/npm
```
where contents of `/usr/bin/npm` is
```
#! /usr/bin/node

# ....
```


## how to give NPM the ability to install its packages globally on Ubuntu - without elevating NPM to sudo


because a global install of any program on linux tends to require sudo priviledges , e.g. the¬
installer script would need to update $PATH - this would require sudo).¬
However because NPM operates outside the ubuntu environment and its not certain what its installer¬
script does, as well as the fact I know NPM works well without sudo e.g. for local installs¬
I choose to configure NPM to install its packages without sudo.¬
This would allow e.g. `npm install -g bower`  without using sudo

you need to configure NPM to copy package files to, and execute from a location that doesnt require `sudo` permissions (I believe the only place in Ubuntu which allows this by default is `/home/user-name/`)  

## How to run NPM packages from anwhere
e.g. run `$ bower ` from anywhere.  
Like any other script or program, need to update the `$PATH` variable that BASH looks to when determining what scripts/programs are available to run from a command prompt

******

### Configure NPM to install new packages into `/home/user` directory 
First need to establish where node is currently configured to install global packages
Based on  [NPM official config docs](https://docs.npmjs.com/cli/config) - as well as various other sources  
run:

    $ npm config get prefix

or 

    $ npm config list

or (to show all config defaults)

    $ npm config ls -l


### NPM **prefix value** determines where node packages are installed.
In other words, if the result of running  `npm config list` looks like this:

    ; userconfig /home/michael/.npmrc
    prefix = "/home/michael/npm"

It means 

* you have a user level config `/home/michael/.npmrc` that NPM will parse **with higher priority than the global/system config file**
* that when you specify a global install `npm install -g protractor` protractor files will be installed into  `/home/michael/npm`

#### Now make the changes!
set the `prefix` directly by using :

    npm config set prefix ~/npm


## Getting the NPM package script files into BASH's path
append (edit) the `.bashrc` file with:

    export PATH="$PATH:$HOME/npm/bin"

and run

    $ source ~/.bashrc

to re-parse the `.bashrc` script

******

## NPM scripts

NPM recognises some "keyword" type script commands/aliases, e.g. text, pre-install.  
These inbuilt commands can be run with `npm <command>`, e.g. `npm test`, to run your own
user scripts, you need to use: 
```
npm run <alias_name_defined_in_package.json>
```
