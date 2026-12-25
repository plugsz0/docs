# lua_newthread Address
in ida, open the idb then go to view->open subviews->strings \
click command + f to search strings and search `Script Start` \
head over to the first and only XREF of the string \
once there click tab to decompile

the first function call immediately after the string (`Script Start`) is the lua_newthread function:

```c
sub_somefunction(a1: v75, a2: v20, a3: "Script Start");
v74 = (_QWORD *)lua_newthread(a1: v20);
```
a short video tutorial demonstrating how to find the address for this function in ida will be released soon.
