[Back to home](Home) | [Back to security](security)

Luks / cryptsetup
=================


---------------------------------------------------------------------------------
How does cryptsetup work?
-------------------------

Note: this is my intuitive reckoning, and not based on anything I have read.  
.  
Firstly, consider how a filesystem is normally "mounted" in UNIX. When you run
the `mount` command, you are basically saying, point this directory - which
exists in the logical computing environment - to the filesystem in the real
electronic block device.  i.e.


                                                    +------------------+
    /media                                          | USB Stick        |
    ├── cdrom -> /cdrom                             | or some other    |
    ├── michael                                     | block device     |
    │   ├── 32G_micro +---------------------------> |                  |
    │   │                                           +------------------+
    │   └── d3b340c2
    └── ubuntu

With dm-crypt managed LUKS volume

    /media                                        +------------------------+
    ├── cdrom -> /cdrom                           | USB stick or block     |
    ├── michael                                   | device                 |
    │   ├── 32G_micro+--------+                   |                        |
    │   │                     |                   |                        |
    │   └── d3b340c2          |                   |                        |
    └── ubuntu                v                   +----------+---------+---+
                                                             ^         |
                         +------------------------------+    |         |
                         |                              |    |         |
                         | /dev/mapper/<mapping_name>   | Encrypted    |
                         |                              |    |         |
                         | this is a dm-crypt managed   |    |         |
                         | mapping, put in place by     |    |         |
                         |                              |    |   Decrypted
                         | cryptsetup open device ...   |    |         |
                         |                              +----+         |
                         |                              |              |
                         |                              | <------------+
                         +------------------------------+



--------------------------------------------------------------------------------
Trouble shooting
----------------


### device-mapper: remove ioctl failed: Device or resource busy

Not sure if this works, I don't understand enough about cryptsetup/luks to force  
 unmount.

* **Solution!** - <http://askubuntu.com/a/682007/388102>
* This may give some extra background - <http://www.saout.de/pipermail/dm-crypt/2013-February/003181.html>

--------------------------------------------------------------------------------
Create a LUKS partition
------------------------

See: Linux filesystem encryption tutorial - <https://www.youtube.com/watch?v=823k8Qk47T0>  
or local downloaded copy

