# UpdaterFunction Address
in ida, open the idb then go to view->open subviews->strings \
click command + f to search strings, and search `[FLog::AppUpdate] checkforUpdate(): No adapter set, so responding NotSupported` \
double click on it \
head over to the first XREF of the string (in this case the string is `[FLog::AppUpdate] checkforUpdate(): No adapter set, so responding NotSupported`) \
once there, click tab to decompile \
locate the function being defined in the pseudocode, that function is the UpdaterFunction:
```cpp
void __fastcall UpdaterFunction(__int64 a1, __int64 a2)
```
