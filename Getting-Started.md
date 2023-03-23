
This page is a quick start guide for using Lotus 1-2-3 on Linux.

# Basics

The first thing you need to know is the 1-2-3 menu is opened with <kbd>/</kbd>.

If you ever change your mind or choose the wrong menu option, just press <kbd>Esc</kbd> to go back one level.

From the menu you can navigate with <kbd>←</kbd> and <kbd>→</kbd>, or just press the first letter of the option you want.

> Tip: The 1-2-3 menu is what allows advanced users to work so efficiently. You can perform complex operations with just a few keystrokes! For example, you can insert a new column with just <kbd>/</kbd><kbd>w</kbd><kbd>i</kbd><kbd>c</kbd><kbd>Enter</kbd>.

## Getting Help

You can get help at any time by pressing the <kbd>F1</kbd> key. This works in most places, and will give you relevant information.

> Tip: If you're entering a formula and press <kbd>F1</kbd>, you will get a reminder about function parameters!

If you make a mistake, you can Undo your last change with <kbd>Ctrl</kbd>+<kbd>F4</kbd>.

# Moving around

The current highlighted cell is called the **cell pointer**, you can move it around with <kbd>←</kbd>,<kbd>→</kbd>,<kbd>↑</kbd>,<kbd>↓</kbd>.

If you want to move to the next empty cell, press <kbd>End</kbd> and then the direction. For example <kbd>End</kbd> <kbd>→</kbd>.

To move between open sheets, use <kbd>Ctrl</kbd>+<kbd>PgUp</kbd> and <kbd>Ctrl</kbd>+<kbd>PgDn</kbd>. Your current sheet is displayed in the top left, highlighted in the screenshot below.

![worksheet](https://user-images.githubusercontent.com/123814/172009031-f37491d0-52cf-48c7-964e-0aaa9aead99b.png)


> Tip: If you want to add a new sheet use `/Worksheet Insert Sheet`. 

# Labels

A *label* is any text not being used in calculations, like notes and headings.

You can create or replace a label in the current cell just by typing some text and pressing <kbd>Enter</kbd>.

If you want to *change* the current cell rather than replace it, press <kbd>F2</kbd>.

> Tip: Most editing commands (like <kbd>←</kbd> and <kbd>→</kbd>) don't work while entering a label to make rapid data entry possible. If you do need to enable them, just press <kbd>F2</kbd>.

## Formatting Labels

You can change how labels appear using the `/Range Label` menu, but it's much faster to use label prefixes. For example, if you wanted the word `Heading` to be centered, you would enter `^Heading`.

| Prefix | Meaning
|--------|--------
|  `^`   | Centered
|  `'`   | Left justified
|  `"`   | Right justified text

> Tip: If you're trying to make a border, use `\-` to fill the whole cell -- It works with any character!

## Columns

If a column is too small, use `/Worksheet Column Set-Width` to adjust it. You can enter a width, or use <kbd>→</kbd> and <kbd>←</kbd> to adjust it interactively.

> Tip: If a cell is too narrow to display the result of a calculation, Lotus will display it as `*****`. This is to make sure you don't see a truncated number and think it is the real result!

You can adjust the width of multiple columns simultaneously with `/Worksheet Column Column-Range Set-Width`.

![columns](https://user-images.githubusercontent.com/123814/172007974-87ef85bd-70b3-4061-ad11-29881f4c9b2a.gif)

### Column Freezing

If you want to lock a row or column in place while moving around, use the `/Worksheet Titles` menu. This is often called *freezing*.

# Values and Formulas

A value usually contains numbers, *@functions* and *cell references* and is used in calculations. You can also use the standard arithmetic operators like `+` and `-`. A value will usually start with a number or a function, such as `123` or `@MAX(2, 3)`.

> Tip: If you want to enter a formula that begins with a cell reference, just prefix it with a `+`. For example, `+A1*B2`.

The primary difference between 1-2-3 formulas and any other spreadsheet you may have used is that functions begin with `@`.

Here is a table of the most common functions, press <kbd>F1</kbd> and select `@Function Index` for a complete list.

| Name       | Description
| ---------- | -----------------------------------
| `@SUM`     | Adds the values in list.
| `@AVG`     | Averages the values in list.
| `@COUNT`   | Counts the number of nonblank cells in list of ranges.

> Tip: Can't remember a formula name? Type the `@`, then press <kbd>F3</kbd> to select from a list!

## Cell References

You can use the contents of other cells in your formulas, just enter the address of the cell, like `A2`, or select it interactively by moving the cell pointer to the cell you want and pressing <kbd>Enter</kbd>.

### Ranges

Many operations in 1-2-3 operate on more than one cell, such as calculating the sum or average. This is called a *range*.

![range](https://user-images.githubusercontent.com/123814/171979220-7c20db2a-f059-4836-9bd4-bb7d34624c5c.gif)

To enter a range interactively, start typing the formula you want to use, for example `@SUM(`. Now use the <kbd>←</kbd>,<kbd>→</kbd>,<kbd>↑</kbd>,<kbd>↓</kbd> keys to move to the top left corner of the range. To tell 1-2-3 that you're selecting a range and not a single cell, press <kbd>.</kbd>.

Now move to the lower right corner of the range, and press <kbd>Enter</kbd>. 1-2-3 will update the formula entry automatically for you. You can also just enter the cell addresses if you know them!

### Absolute References

If you want 1-2-3 to always use the same cell, even if you copy the formula somewhere else, just prefix it with a `$`, like `$A$2`.

## Formatting Values

There are many options for choosing how numbers are displayed (Currency, Scientific, Percentages, etc) and the level of precision you want. Select the format from the `/Range Format` menu.

### Dates

The best way to enter dates in 1-2-3 is to use the `@DATE` function, the syntax is `@DATE(Year, Month, Day)`. This will produce a *date number*, and you choose a formatting option in `/Range Format Date`.

![dates](https://user-images.githubusercontent.com/123814/172013513-6bf261ee-7135-45d7-bd01-e2e2fd36c17f.gif)

You can also directly enter dates in the form `22-Jul-2022`, which will be converted into a *date number*. 

> Tip: Want to create a heading for each month automatically? Use `/Data Fill`

If you are recording times, you can enter them in the format `11:32` (24hr), or `1:45 PM` (12hr). These will be automatically converted on entry, just set the format option to view them.

# Graphs

Lotus 1-2-3 supports several chart types, with many configurable options. Try pressing <kbd>F10</kbd> to see a sample graph of your data.

If it doesn't look right, or you want to configure axis, legends, labels, colors or more you can use the `/Graph` menu.

See [Graphs](https://github.com/taviso/123elf/wiki/Graphs) for more information.

# Files

You can open and save files from the `/File` menu, `/File Retrieve` will open an existing file.

> Tip: The default save location is configurable, you can change it with `/Worksheet Global Default Dir`.

## Multiple Files

You can open multiple files simultaneously using the `/File Open` menu. This is useful if you want to compare two worksheets.

For example, you might want to open `jan_sales.wk3` and `feb_sales.wk3` and compare the figures.

To switch between all your open sheets, use <kbd>Ctrl</kbd>+<kbd>PgUp</kbd> and <kbd>Ctrl</kbd>+<kbd>PgDn</kbd>. When you reach the end of one file, you will move to the first sheet of the next file. To jump ahead to the next file immediately, hit <kbd>Ctrl</kbd>+<kbd>End</kbd> then <kbd>Ctrl</kbd>+<kbd>PgUp</kbd>.

You can also see a list of open files with `/File List Active`.

> Tip: You can reference ranges from other files! Use the syntax `<<>>`, for example `@SUM(<<filename.wk3>>A:A1..B:A2)`.

## Windows

You can split the screen between multiple files, either *Horizontally* or *Vertically* using the `/Worksheet Windows` menu.

There are two main benefits of using split windows. The first is that 1-2-3 can synchronize scrolling between two files or sheets, allowing you to compare figures easily.

![windows](https://user-images.githubusercontent.com/123814/173855533-6b2d09e0-0d23-4fc1-99d7-318fd03f97eb.gif)

The second is that you can interactively select ranges from one window, and use them in the other!

To switch between active windows, press <kbd>F6</kbd>.

### Perspective Mode

Perspective mode is a neat way to work with several sheets simultaneously.

![perspectivesa](https://user-images.githubusercontent.com/123814/173251674-cb29357d-8686-4dde-83bc-17c441957512.png)

If you have multiple sheets or files open, try `/Worksheet Window Perspective` to enable it. You can turn it off with `/Worksheet Window Clear`.

# Macros

Lotus 1-2-3 supports keystroke macros, an easy way to automate repetitive tasks. As you navigate around worksheets and menus by pressing keys, you can save these keystrokes and play them back later.

Let's try a simple example, imagine that we want to duplicate a column of values.

## Macro Example

The first step in creating a macro is to perform the operation you want to automate.

In this case, I want to copy some values, so I will enter the following keys:

1. <kbd>/</kbd> <kbd>C</kbd> to select `Copy` from the menu.
2. <kbd>End</kbd> <kbd>↓</kbd> <kbd>Enter</kbd> to select all cells to the next empty cell.
3. <kbd>→</kbd> <kbd>Enter</kbd> to copy them to the next column.

Here is how this should look.

![copycol](https://user-images.githubusercontent.com/123814/171979372-4028fbab-9626-4f00-b1d8-f524a95cc333.gif)

## Recording a macro

Lotus remembers the last few keystrokes you entered, and can recall them for you. Press <kbd>Alt</kbd>+<kbd>F2</kbd> and Select `Copy` and Lotus will display the keystrokes it just saw.

> Tip: In Lotus macros `~` means <kbd>Enter</kbd>, and the cursor keys are `{U}`, `{D}`, `{L}` and `{R}` for Up, Down, Left and Right.

Move the cursor to the first keystrokes you wanted to save, in our case <kbd>/</kbd> <kbd>C</kbd>, and press <kbd>Tab</kbd>.

Now move to the last keystroke we want to save, the `~` after the `{R}`, and press <kbd>Enter</kbd>. Lotus will prompt you to save your keystrokes some where. You can choose some empty space in your sheet for now.

![savekeystokes](https://user-images.githubusercontent.com/123814/171979433-4a4d0986-93f8-4fb2-91ce-f087cc6ebaa3.gif)

> Tip: I like to keep my macros in a separate sheet to keep my worksheets neat.

## Playing a macro

Now that you've saved your keystrokes, we need to play them back.

Lotus uses named ranges to save macros, so choose `/Range Name Create` and give your macro a name, perhaps `DUPLICATE`.

Select all the cells in your macro, and then press <kbd>Enter</kbd>.

Now move the cell pointer to the top of a column you want to copy, and press <kbd>Alt</kbd>+<kbd>F3</kbd>. Choose `DUPLICATE` from the menu, and the column should be duplicated!

![duplicate](https://user-images.githubusercontent.com/123814/171979447-e79a18b9-3ad3-4bcc-ae73-e97bbba08e8d.gif)

## Macro Keys

Using the Run menu works for macros you don't use very often, but if you use them all the time you will want to use macro keys.

If you name your macro the special name, `\A`, the macro will be automatically run when you press <kbd>Alt</kbd>+<kbd>A</kbd>.

This works for any letter, you can bind up to 26 macros to keys, <kbd>Alt</kbd>+<kbd>A</kbd> - <kbd>Alt</kbd>+<kbd>Z</kbd>.

### Autoexec macros 

There is one more special macro name. If you name your macro `\0`, it is considered the *AutoExec* macro.

The AutoExec macro is automatically executed when you open your worksheet, it can perform tasks like update stock prices, for example.

> Tip: AutoExec can be enabled or disabled from the `/Worksheet Global Default Autoexec` menu.

## Scripting

Lotus macros can be extended beyond keystroke macros with branching logic, subroutines, file I/O, external commands, interactive menus, and more. These features are beyond the scope of this introduction, but the full documentation is available [here](https://archive.org/details/lotus-1-2-3-release-3.1-reference/Lotus%201-2-3%20Release%203.1%20-%20Reference/).

[^1]: Traditionally, Lotus uses <kbd>Alt</kbd>+<kbd>F4</kbd> for Undo, but that can be hard to enter on modern systems.