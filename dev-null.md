[Back to home](Home.md) | [Back to shell tools](shell-tools.md)

# dev null

******

a common practice is to pipe bash shell output to a command line like this 
```
<command>  > /dev/null  # STDOUT sent to /dev/null
```
or
```
<command> > /dev/null 2>&1 
```
Im guessing the `2>` means redirect STDERR.  
STDOUT has the assigned number 1 and STDERR has the assigned number 2.  
Im guessing the '&1' is a backreference which may be a generic shell thing or may only apply in this specific scenario (I dont yet know).  
But the combined result is redirect standard error stream to the same place as STDOUT which was just specified