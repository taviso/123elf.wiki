This is a list of known bugs in Lotus 1-2-3 for UNIX.

##### `@INFO("osreturncode")`

- The call `@INFO("osreturncode")` returns incorrect values.

This is because on UNIX `system()` returns the exit code, but on Linux `system()` returns the wait status. This is easy to change, but it's unclear if this should be fixed - perhaps someone might want the wait status for some reason (please open an issue if you have an opinion).

As a workaround you can use `@INFO("osreturncode") / 2^8`.

##### STEP mode

- STEP mode does not display the current macro command, see [#101](https://github.com/taviso/123elf/issues/101).

On MS-DOS, STEP mode would display the current macro command as it plays. This feature does not seem to work correctly on UNIX, the reason is unclear. The macro does STEP correctly, the status line is just not updated.

This may be fixed in future.