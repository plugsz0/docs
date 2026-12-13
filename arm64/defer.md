# defer Address
in ida, open the idb then go to view->open subviews->strings\
click command + f to search strings, and search `desynchronize` \
head over to the first and only XREF of the string (in this case the string is `desynchronize`) \
once there, click tab to decompile \
locate at the function pointer assignment directly under it:
```c
    qword_GLOBAL = (__int64)"desynchronize";
    qword_GLOBAL = (__int64)desynchronize; // used in task.desynchronize(), this is the desynchronize address/function
    qword_GLOBAL = (__int64)"defer";
    qword_GLOBAL = (__int64)defer; // used in task.defer(), this is the defer address/function
```

(in this pseudocode, as in all of the docs, functions have been renamed from their `sub_addr` format to their respective function names. this means that the defer function has been renamed to `defer` to avoid confusion. in IDA, it would look more like this):
```c
    qword_10736E078 = (__int64)"defer";
    qword_10736E080 = (__int64)sub_1014841FC; // used in task.defer(), this is the defer address/function

    // function pointer assigned to defer: sub_1014841FC
```
once you've located the function pointer assigned to defer, you've found the defer function.

for the sake of keeping these docs simple for beginners we are use the string `desynchronize` for this doc as it has only one xref. \
i personally would rather use `defer`, it just has more xrefs so to know which one you'd have to go through all or at least most of them (there's not that many for defer tho only like 4).

a short video tutorial demonstrating how to find the address for this function in ida will be released soon.
