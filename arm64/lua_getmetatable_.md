# lua_getmetatable_ Address
in ida, open the idb then go to view->open subviews->strings \
click command + f to search strings and search `__metatable` \
go through all of the XREFs of the string until you find a function that calls another function inside an if statement, with `a1` and `1` as the args. the function inside the `if` statement should be followed by a function call that passes `a1`, `1`, and `__metatable` as the args. \
the function being called in the `if` statement is the lua_getmetatable function.
```c
__int64 __fastcall luaB_getmetatable(__int64 a1)
{
  luaL_checkany(a1, a2: 1);
  if ( lua_getmetatable(a1, a2: 1) )
    luaL_getmetafield(a1, a2: 1, a3: "__metatable");
  else
    lua_pushnil(a1);
  return 1;
}
```

a short video tutorial demonstrating how to find the address for this function in ida will be released soon.
