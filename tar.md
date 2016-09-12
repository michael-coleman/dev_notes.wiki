[Back to home](Home) | [Back to shell-tools](shell-tools)


tar
===

Note: it seems in this circumstance (only with `.deb` packages?), the command `tar -xvf <archive>` will dump
the files into the current directory

```
% lh
total 176K
drwxr-xr-x  2 michael michael 4.0K Sep 12 10:59 .
drwxrwxrwt 19 root    root     12K Sep 12 10:56 ..
-rw-r--r--  1 michael michael  882 Sep 12 10:57 control.tar.gz
-rw-r--r--  1 michael michael  74K Sep 12 10:57 data.tar.xz
-rw-r--r--  1 michael michael    4 Sep 12 10:57 debian-binary
-rw-r--r--  1 michael michael  75K Aug  5 08:39 htop_2.0.1-1ubuntu1_amd64.deb
```

and run tar

```
michael@X54C:/tmp/htop_deb% tar -xvf control.tar.gz
./
./control
./md5sums
michael@X54C:/tmp/htop_deb% lh
total 184K
drwxr-xr-x  2 michael michael 4.0K Aug  5 08:06 .
drwxrwxrwt 19 root    root     12K Sep 12 10:56 ..
-rw-r--r--  1 michael michael  667 Aug  5 08:06 control
-rw-r--r--  1 michael michael  882 Sep 12 10:57 control.tar.gz
-rw-r--r--  1 michael michael  74K Sep 12 10:57 data.tar.xz
-rw-r--r--  1 michael michael    4 Sep 12 10:57 debian-binary
-rw-r--r--  1 michael michael  75K Aug  5 08:39 htop_2.0.1-1ubuntu1_amd64.deb
-rw-r--r--  1 michael michael  498 Aug  5 08:06 md5sums
```

In this instance it seems extracting `<archive.tar.gz>`  is similar to "ar" tar  
dumps output and you have to handle output yourself (is this just a `.deb` package  
thing)
		
		    mkdir -v <archive_dir>
		    tar xvf <archive.tar.gz> -C <archive_dir>

example

```
% tar xvf control.tar.gz -C control
./
./control
./md5sums
michael@X54C:/tmp/htop_deb%
michael@X54C:/tmp/htop_deb%
michael@X54C:/tmp/htop_deb% lh
total 180K
drwxr-xr-x  3 michael michael 4.0K Sep 12 12:25 .
drwxrwxrwt 19 root    root     12K Sep 12 12:19 ..
drwxr-xr-x  2 michael michael 4.0K Aug  5 08:06 control
-rw-r--r--  1 michael michael  882 Sep 12 10:57 control.tar.gz
-rw-r--r--  1 michael michael  74K Sep 12 10:57 data.tar.xz
-rw-r--r--  1 michael michael    4 Sep 12 10:57 debian-binary
-rw-r--r--  1 michael michael  75K Aug  5 08:39 htop_2.0.1-1ubuntu1_amd64.deb
```

and 

```
% tree
.
├── control
│   ├── control
│   └── md5sums
├── control.tar.gz
├── data.tar.xz
├── debian-binary
└── htop_2.0.1-1ubuntu1_amd64.deb
```