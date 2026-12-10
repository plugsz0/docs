# Print Address
in ida, open the idb then go to view->open subviews->strings \
click command + f to search strings, and search `Current identity is %d` \
double click on it \
head over to the first XREF of the string (in this case, `Current identity is %d`) \
once there, click tab to decompile \
the  function taking the args `0, "Current identity is %d"` is the print function

a short 56 second video tutorial on how to find the print address:
[![Video Tutorial](https://img.youtube.com/vi/DAB2IeA-hnE/maxresdefault.jpg)](https://www.youtube.com/watch?v=DAB2IeA-hnE)
