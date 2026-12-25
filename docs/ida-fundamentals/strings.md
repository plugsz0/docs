# Strings

### Why are strings important in Reverse Engineering?
Strings are important in Reverse Engineering (RE) as they can help you identify and locate different functions and functionality in a binary.

### Example
In the [print documentation](docs/arm64/print.md), we searched for the string `Current identity is %d` because it's used by the `PrintIdentity()` function. Since `PrintIdentity()` obviously uses Roblox's own print() function, searching for this string makes it easier for us to locate the `PrintIdentity()` function which ultimately makes it easier to locate the `print()` function, making the [print documentation](docs/arm64/print.md) a good example of why strings are important in reverse engineering.

### How to search for strings in IDA
To open the subview (tab) that allows you to search through strings, navigate to `View` -> `Open subviews` -> `Strings`. \
Once there, press `Command` + `F` on your keyboard to search for a string of your choice.
