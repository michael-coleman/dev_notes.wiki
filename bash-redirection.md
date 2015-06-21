[Back to home](Home.md) | [Back to bash](bash-scripting.md)

# REDIRECTION

******

## dev null

******

### to pipe STDOUT to dev null
 
```
<command>  > /dev/null  # STDOUT sent to /dev/null
```
.  

### to pipe STDERR to `/dev/null` (I think this is correct - not 100%)

```
<command> 2> /dev/null
```
.  
******

#### Another option - I dont understand what this does though

```
<command> > /dev/null 2>&1 
```
Im guessing the `2>` means redirect STDERR.  
STDOUT has the assigned number 1 and STDERR has the assigned number 2.  
Im guessing the '&1' is a backreference which may be a generic shell thing or may only apply in this specific scenario (I dont yet know).  
But the combined result is redirect standard error stream to the same place as STDOUT which was just specified