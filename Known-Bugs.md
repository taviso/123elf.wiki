This is a list of known bugs in Lotus 1-2-3 for UNIX.

##### `@INFO("osreturncode")`

- The call `@INFO("osreturncode")` returns incorrect values.

This is because on UNIX `system()` returns the exit code, but on Linux `system()` returns the wait status. This is easy to change, but it's unclear if this should be fixed - perhaps someone might want the wait status for some reason (please open an issue if you have an opinion).

As a workaround you can use `@INFO("osreturncode") / 2^8`.