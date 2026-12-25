# getglobalstate Address
getglobalstate is pretty easy to find once you find the [lua_newthread address](lua_newthread.md)

once you've located lua_newthread, the first arg it's called with is the getglobalstate address:
```c
v74 = (_QWORD *)lua_newthread(a1: v20);
```

as you can see, it shows us `a1: v20`. this means the first argument the function is being called with (in this case, the only argument) is the 20th variable in the pseudocode \
as i said earlier, the first argument lua_newthread is being called with is the getglobalstate function. this means that `v20` (variable 20) holds our getglobalstate address \
finally, to pinpoint getglobalstate, scroll up until you see `v20`. the function stored in this variable is our getglobalstate function:
```c
v20 = getglobalstate(a1: v19, a2: v81, a3: v63);
```
a short video tutorial demonstrating how to find the address for this function in ida will be released soon.
