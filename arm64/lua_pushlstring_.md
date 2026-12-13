# lua_pushlstring_ Address
in ida, open the idb then go to view->open subviews->strings \
click command + f to search strings, and search `unfinished capture` \
head over to the first and only XREF of the string (in this case the string `unfinished capture`) \
once there, click tab to decompile

once you're in pseudocode view, navigate from the string we just x-ref'd down to the function in the return statement. that function is lua_pushlstring_ function:
```c
  if ( v6 != -2 )
  {
    if ( v6 == -1 )
      sub_1024ADDFC(a1: v7, a2: "unfinished capture");
    v8 = *(_QWORD *)(v5 + 48);
    return lua_pushlstring_(a1: v7, a2: v8, a3: v6);
  }
```
a short video tutorial demonstrating how to find the address for this function in ida will be released soon.
