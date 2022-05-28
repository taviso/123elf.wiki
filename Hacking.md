Tips for developers who want to hack on 123, fixing bugs or making improvements.

# Rewriting Routines

You've found that a function doesn't work and want to rewrite it.

* Add the symbol name to `undefine.lst`
* Use a disassembler to make sure you understand the prototype.
* Write your own implementation, that's it!

Are you trying to change an @FUNCTION? I usually add these to `atfuncs.a`, to keep them all together. There are some existing examples you can see.

# Hooking/Wrapping Routines

You want to add your own code to examine or change parameters.

* Rename the symbol in `redefine.lst`, call it something like `__unix_originalname`.
* Add the **new** name to `globalize.lst`, so that you can call it from your code.
* Now implement `originalname`, and call `__unix_originalname`

