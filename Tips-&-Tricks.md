A collection of helpful tips and tricks.

##### Navigating Named Ranges

You probably know that you can press <kbd>F3</kbd> while entering a formula to select from a list of names or @functions. You might not know that if you press <kbd>F3</kbd><kbd>F3</kbd> instead, a fullscreen list is displayed. This screen is much easier to navigate if you have large number of names.

##### Point Mode

Did you know that while in `POINT` mode you can transfer the cursor to another corner using <kbd>.</kbd>? This useful trick lets you easily reshape a range without starting over!

##### Repeating Keys

When writing macros, you often want to skip n rows or columns ahead. Rather than `{L}{L}{L}{L}` You can write `{L 4}` to move left 4 columns. This works for most keys.

You might not know that the count can be a cell (e.g. `A:A34`), named range, or an expression (e.g. `@COUNT(A1..A8192)`) too!

##### Formula Notes

You can enter comments to remind yourself how a complicated formula works, or where magic values come from. Just use the `;` operator.

```
@INDEX($A$1..$IV$1,@COUNT($A$1..$IV$1)-1,0); The last occupied cell of A1..IV1
```

```
0.0523; County Sales Tax
```

##### Expert Puzzles

If you're a 123 expert, try [these puzzles](https://archive.org/details/123TESTS_ZIP), or [this](https://lock.cmpxchg8b.com/doom.html) adventure game!

##### Escaping Menus

If you're several levels deep in a menu, returning to `READY` mode can require hitting <kbd>Esc</kbd> quite a few times.

In most cases, you can just hit <kbd>Ctrl</kbd>+<kbd>c</kbd> instead to return to `READY` mode immediately.

