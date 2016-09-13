[Back to home](Home) | [back to shell tools](shell-tools)

Awk
===

This example comes from this SO post where my answer was deleted
http://stackoverflow.com/questions/39202326/sum-numbers-in-lines-grouped-in-blocks-with-headers-with-bash-and-awk

### How can I get the sum of the numbers for each host 
(without using temporary files)

```
Assuming I have the following example output:

    Node hostabc foofoofoo
            1 foo
            1 ...
            1 ...
            1 ...
            1 ...
            5 ...
    Node hostcde ...
            1 ...
            10 ...

How can I get the sum of the numbers for each host (without using temporary files, and using Bash and AWK only)?

For example:

    hostabc		10
    hostcde		11
```

Answer:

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
