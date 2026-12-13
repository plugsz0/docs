# Strings

### Why are strings important in Reverse Engineering?
Strings are important in Reverse Engineering (RE) as they can help you identify and locate different functions and functionality in a binary.

#### Example
An example of strings being useful is when you're locating the [print](arm64/print.md) function in the RobloxPlayer binary using the string `Current identity is %d`. \
In the [print documentation](arm64/print.md), we searched for `Current identity is %d` because it's used by the `PrintIdentity()` function. Since `PrintIdentity()` obviously uses Roblox's own print() function, searching for this string makes it easier for us to locate the `PrintIdentity()` function which ultimately makes it easier to locate the `print()` function, making the [print documentation](arm64/print.md) a good example of why strings are important in reverse engineering.

##### How to search for strings in IDA
To open the subview (tab) that allows you to search through strings, navigate to `View` -> `Open subviews` -> `Strings`. \
Once there, press `Command` + `F` on your keyboard to search for a string of your choice.
