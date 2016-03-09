[Back to home](Home.md) | [Back to shell tools](shell-tools.md)

# diff and colordiff

------

## colordiff

```
sudo apt-get install colordiff
```

#### Usage

(just replace diff command with `colordiff`)


------

## usage

#### diffing a project folder + subfolders (or collection of project folders + subfolders)

a common use case will be diffing a folder and all of its contents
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

------

## **Interpreting the output of diff**

Need to read output carefully as the formatting (or lack thereof) of certain "differences" will often just have a one liner, with no margin or formatting to alert attention to the difference.

### where binary files are different  
there is only a small one liner - with no padding etc, e.g. something like
```
<file> not present
```
.  

### when a `diff`'ed directory does not contain files or **entire directories** - that the other does

in which case **this is an entire file or directory that is missing!** - possibly thousands of lines of code.  
e.g. in the example below, where I removed and **entire directory** the only evidence is `Only in composer: libs`

```bash
michael@trusty-ssd:~/www/02_experiments/02_PHP/php-libraries-standalone-components/composer$ colordiff -r composer composer-copy/
Only in composer: libs

```
.  
### differences in text (code) between 2 files 

This output is very clear and verbose, when two text based files are `diff`'ed and each has different text, this will create alot of text where every single character difference is output to terminal.  
.  

------

### Issues "diffing" directories containing git repos
git and its `.git` directory seems to interfere with the `diff -r` output i.e. EXIT status is 2.
.  

------

#### diff resources 

* `info diff` in addition to `man diff`  
.
* <https://www.mkssoftware.com/docs/man1/diff.1.asp>  
.
* Introduction to basics - <https://www.youtube.com/watch?v=5_dyVrvbWjc&feature=iv&src_vid=TcJkLV1EeuU&annotation_id=annotation_773444063>  
Explains:
    * how to interpret the diff output in the context of patching i.e. `a`, `c`, `d` meanings and also `<,>` meanings 
