To handle errors in Win32, the <code>GetLastError()</code> function is used, which returns an error code.\
The library provides the ability to display an error description on the screen using the <code>console_print_error()</code> function.

Example:
```c

console_cursor_pos(-1, -1);
console_print_error(GetLastError());

```
Output:

```
The parameter is incorrect.
```