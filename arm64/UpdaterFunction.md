# UpdaterFunction Address
In IDA, open the idb then go to `view`->`open subviews`->`strings` \
Click `Command` + `F` to search strings, and search `[FLog::AppUpdate] checkforUpdate(): No adapter set, so responding NotSupported` \
Double click on it \
Head over to the first XREF of the string \
Once there, click tab to decompile \
Locate the function being defined at the beginning of the pseudocode, that function is the UpdaterFunction:
```cpp
void __fastcall UpdaterFunction(__int64 a1, __int64 a2)
```

A short video tutorial demonstrating how to find the address for this function in ida will be released soon.
