# Getting Started

This page is a quick start guide for using Lotus 1-2-3 on Linux.

# Basics

The first thing you need to know is the 1-2-3 menu is opened with <kbd>/</kbd>.

If you ever change your mind or choose the wrong menu option, just press <kbd>Esc</kbd> to go back one level.

From the menu you can navigate around with <kbd>←</kbd> and <kbd>→</kbd>, or just press the first letter of the option you want.

> Tip: The 1-2-3 menu is what allows advanced users to work so efficiently. You can perform complex operations with just a few keystrokes! For example, you can insert a new column with just <kbd>/</kbd><kbd>w</kbd><kbd>i</kbd><kbd>c</kbd><kbd>Enter</kbd>.

## Getting Help

You can get help at any time by pressing the <kbd>F1</kbd> key. This works in most places, and will give you relevant information.

> Tip: If you're entering a formula and press <kbd>F1</kbd>, you will get a reminder about function parameters!

If you make a mistake, you can Undo your last change with <kbd>Ctrl</kbd>+<kbd>F4</kbd>.

# Moving around

The current highlighted cell is called the **cell pointer**, you can move it around with <kbd>←</kbd>,<kbd>→</kbd>,<kbd>↑</kbd>,<kbd>↓</kbd>.

If you want to move to the next empty cell, press <kbd>End</kbd> and then the direction. For example <kbd>End</kbd> <kbd>→</kbd>.

You can also move forward one page at a time, hit <kbd>Tab</kbd> to move to the next column horizontally, or <kbd>PgDn</kbd> to move vertically.

To move between open sheets, use <kbd>Ctrl</kbd>+<kbd>PgUp</kbd> and <kbd>Ctrl</kbd>+<kbd>PgDn</kbd>.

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

# Formulas

Now that you can enter *labels*, lets learn about *values* and *formulas*.

> Tip: Can't remember a formula name? Press <kbd>F3</kbd> to select from a list.


# Ranges

Many operations in 1-2-3 operate on a group of cells, such as calculating the sum or average. This group is called a *range*.

![range](https://user-images.githubusercontent.com/123814/170801841-7c09e464-8b5a-4921-9350-f0ad6cc76db1.gif)

To enter a range interactively, start typing the formula you want to use, for example `@SUM(`. Now use the <kbd>←</kbd>,<kbd>→</kbd>,<kbd>↑</kbd>,<kbd>↓</kbd> keys to move to the top left corner of the range. To tell 1-2-3 that you're selecting a range and not a single cell, press <kbd>.</kbd>.

Now move to the lower right corner of the range, and press <kbd>Enter</kbd> or <kbd>)</kbd>. 1-2-3 will update the formula entry automatically for you. You can also just enter the cell addresses if you know them!

# Formatting
# Graphs

![123-sinewave](https://user-images.githubusercontent.com/123814/170833812-a10ef269-98b0-4b94-a7da-97d31f81590e.gif)


# Windows
# Files
# Macros
# Scripting

[^1]: Traditionally, Lotus uses <kbd>Alt</kbd>+<kbd>F4</kbd> for Undo, but that can be hard to enter on modern systems.