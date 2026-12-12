# UpdaterFunction Address
in ida, open the idb then go to view->open subviews->strings \
click command + f to search strings, and search `[FLog::AppUpdate] checkforUpdate(): No adapter set, so responding NotSupported` \
double click on it \
head over to the first XREF of the string \
once there, click tab to decompile \
locate the function being defined in the pseudocode (this will be at the top of the pseudocode), that function is the UpdaterFunction:
```cpp
void __fastcall UpdaterFunction(__int64 a1, __int64 a2)
```

a short video tutorial demonstrating how to find the address for this function in ida will be released soon.
