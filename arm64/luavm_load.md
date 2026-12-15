# luavm_load Address
in ida, open the idb then go to view->open subviews->strings \
click command + f to search strings, and search `loadstring() is not available` \
head over to the first and only XREF of the string \
once there, click tab to decompile \
scroll down in the pseudocode until you see a function taking the args "call" and "loadstring" \
look for a function taking 5 args somewhere under the one we just located (the one taking the args "call" and "loadstring"), this function is the luavm_load function:
```c
v27 = luavm_load(a1, a2: &v35, a3: v25, a4: 0, a5: 0);
```
a short video tutorial demonstrating how to find the address for this function in ida will be released soon.
