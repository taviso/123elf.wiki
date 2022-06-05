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

# Keymap format

The output each key generates differs for every terminal, but luckily most modern terminals are xterm compatible. If you're reading this, you're probably not using an xterm-compatible terminal and want to get it to work.

The keymap files map the output of each key to a lotus function, and are stored as a binary tree. 

For example, <kbd>PgUp</kbd> might generate `\e[6~` and <kbd>→</kbd> might generate `\e[C`

It could be stored like this:

```
                \e
                /\
               [  Escape
              /\
             6  C
            /\   \
           ~  ?  Right
           |
          PgUp
```

This way you navigate the tree to figure out what the user just pressed. There is a basic working implementation in the keymap directory that queries `terminfo` what each sequence is. You can try running it to generate a keymap for your `$TERM`, but you might find there are missing keys.

This is relatively easy to fix, but is not currently automated.