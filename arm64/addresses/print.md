# Print Address
in ida, open the idb then go to view->open subviews->strings \
click command + f to search strings, and search `Current identity is %d` \
double click on it \
head over to the first and only XREF of the string (in this case the string is `Current identity is %d`) \
once there, click tab to decompile \
the  function taking the args `0, "Current identity is %d"` is the print function:
```c
{
  print(a1: 0, __format: "Current identity is %d", a3: v5, a4: v6, a5: v7, a6: v8, a7: v9, a8: v10, a9: v3); // addr for the print function
}
```

a short 56 second video tutorial on how to find the print address:
[![Video Tutorial](https://img.youtube.com/vi/DAB2IeA-hnE/maxresdefault.jpg)](https://www.youtube.com/watch?v=DAB2IeA-hnE)
