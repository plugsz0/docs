# luaL_errorL_ Address
in ida, open the idb then go to view->open subviews->strings \
click command + f to search strings, and search `Calling '%.*s' on '%s' failed with an error` \
head over to the first and only XREF of the string (in this case the string is `Calling '%.*s' on '%s' failed with an error`) \
once there, click tab to decompile \
the function referencing the string is the luaL_errorL_ function: 
```c
    {
      if ( a2 != 0 )
      {
        v38 = v65;
        luaL_errorL_(a1: &v46, a2: *a3);
        (*(void (__fastcall **)(_BYTE *__return_ptr))(*(_QWORD *)v46 + 184LL))(a1: v66);
        sub_1024ADDFC(
          a1: a2,
          a2: (__int64)"Calling '%.*s' on '%s' failed with an error",
          a3: v39,
          a4: v40,
          a5: v41,
          a6: v42,
          a7: v43,
          a8: v44,
          a9: v38);
      }
    }
```

i will switch to the "this function is not supported in type functions" method as it's more stable \

a short video tutorial demonstrating how to find the address for this function in ida will be released soon.
