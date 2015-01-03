[Back to home](Home.md)

# Node JS

****************

## how to install node modules globally on Ubuntu - without using sudo

If you want to run commands like `npm install -g protractor` without using sudo you need to 

* Configure NPM to copy files to a location that doesnt require `sudo` permissions (I believe the only place in Ubuntu which allows this by default is `/home/user-name/`)

### First need to establish where node is currently configured to install global packages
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

## Not necessary - but good to know info
The default prefix on ubuntu 14.04 is `/usr`, which means that npm  will create a symlink in `/usr/bin`, and these symlinks will point to binaries (in a lib ? folder or similar).  
for example if you run 

    $ ls -al  /usr/bin | grep npm
    you will get something like
    lrwxrwxrwx  1 root root 38 Oct 25 13:28 npm -> ../lib/node_modules/npm/bin/npm-cli.js
     

This `/usr/bin` is already  on the PATH. and hence global packages run from anywhere.

If you run `$ npm config ls -l` you can see the `key : value` pair for `userconfig = /home/your-user-name/.npmrc` i think this means *if the .npmrc and any key/values within exist* then use those settings will override the main npm settings.

#### Now make the changes!
set the `prefix` directly by using :

    npm config set prefix ~/npm

append (edit) the `.bashrc` file with:

    export PATH="$PATH:$HOME/npm/bin"

and run

    $ source .bashrc

to re-parse the `.bashrc` script