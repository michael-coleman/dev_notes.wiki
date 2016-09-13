[Back to home](Home) | [back to shell tools](shell-tools)

Awk
===



```
#!/bin/bash

awk '
/^Node/ {
    # this block runs if - and only if /^Node/ is matched
    host=$2
    # next means go to the next record - which also means that the
    #  block after this one WONT run
    next
}
{
    # this block runs every time /^Node/ is not matched
    # Add to my_dict[host]
    my_dict[host]+=$1
}
# Once the end of input has been reached
END{
    for(named_key in my_dict) {
        # Print the total along with the name
        printf "%s %s\n", named_key, my_dict[named_key]
    }
}' subject.txt
```
