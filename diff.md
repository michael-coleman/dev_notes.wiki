[Back to home](Home.md) | [Back to shell tools](shell-tools.md)

## Introductory notes

#### Structure/nature of diff
the output of the command `diff obj1 obj1`, is like `diff` saying 

> here are the changes to need to do to make **obj1** the same as **obj2**

#### Paying careful attention to the output of diff
Need to read output carefully as the formatting (or lack thereof) of certain "differences" will often just have a one liner, with no margin or formatting to alert attention to the difference. e.g.

* where binary files are different  
* where one directory does not contain files the other has, in which case **this is an entire file that is missing!** - possibly thousands of lines of code.

On the other hand, when two text based files are `diff`'ed and each has different text, this will create alot of text where every single character difference is output to terminal.  

#### Issues "diffing" directories containing git repos
git and its `.git` directory seems to interfere with the `diff -r` output i.e. EXIT status is 2.

#### diff resources 

* `info diff` in addition to `man diff`
* <https://www.mkssoftware.com/docs/man1/diff.1.asp>
* Introduction to basics - <https://www.youtube.com/watch?v=5_dyVrvbWjc&feature=iv&src_vid=TcJkLV1EeuU&annotation_id=annotation_773444063>

#### diff usage

#### diffing a project

Note a common use case will be diffing a folder and all of its contents
e.g. a folder containing a web project or a collection of web projects etc
example:

```
#!bash

michael@trusty-ssd:~$ colordiff -r ~/www/02_experiments/02_PHP/native-php/PDO ~/Dropbox/www/02_experiments/02_PHP/native-php/PDO
diff -r /home/michael/www/02_experiments/02_PHP/native-php/PDO/pdo.php /home/michael/Dropbox/www/02_experiments/02_PHP/native-php/PDO/pdo.php
2a3,4
> # THis is an edit
> 
```



#### diff output with colors

colordiff pretty nice  
(just replace diff command with `colordiff`)
```
sudo apt-get install colordiff
```