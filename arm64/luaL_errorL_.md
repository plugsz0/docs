# luaL_errorL_ Address
in ida, open the idb then go to view->open subviews->strings \
click command + f to search strings, and search `configuration execution timed out` \
head over to the first and only XREF of the string (in this case the string is `configuration execution timed out`) \
once there, click tab to decompile \

the function being called with the args `configuration execution timed out` is the luaL_errorL_ function:
```c
  {
    rep = (_QWORD *)result.__d_.__rep_;
    result.__d_.__rep_ = std::chrono::steady_clock::now().__d_.__rep_;
    if ( result.__d_.__rep_ - *rep >= rep[1] )
      luaL_errorL_(a1, a2: "configuration execution timed out");
  }
```

a short video tutorial demonstrating how to find the address for this function in ida will be released soon.
