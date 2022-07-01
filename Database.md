123 works best as an interactive workbook for entering, managing and querying moderate amounts of data.

However, 123 can be used as a simple interactive database for small datasets!

This page works through an example of the database features.

# Importing Data

123 can import and parse plain text, such as logfiles, or comma separated values. 

## CSV

To import a CSV file, use `/File Import Numbers`.

All fields that are not numbers must be quoted, or 123 will discard them.

You can use the utility `csvtool` to reformat the CSV if necessary.

## Format Lines

If you have a column of labels that you want converted into values, Format Lines tell 123 how to translate them.

Let's start with a simple example, a column that contains a label that should be a value.

In this sheet you can see the Market cap column contains labels, that should be values.

![image](https://user-images.githubusercontent.com/123814/176966178-3d0c0abb-334d-41c3-a961-a0b155ea4abe.png)

1. Move to the top of the column, and use `/Data Parse Format Create`, this will create a Format Line.
2. You can edit the format if you like, but in this case the default is correct.
3. Choose an `Input-Column` and `Output-Range`, and then choose `Go`
4. The column should be converted, you can now delete the Format Line.

![dataparse](https://user-images.githubusercontent.com/123814/176967538-8aae14bd-6c92-47d3-ad22-35dcb7e9a3cc.gif)

### Formats

Format lines can be used to parse complex input lines, and are especially useful with `/File Import Text`, as arbitrary plain text can be parsed.

| Symbol | Description
|---|-------------------------------------------------------------|
| L |  Represents the first character of a label block.           |
| V |  Represents the first character of a value block.           |
| D |  Represents the first character of a date block.            |
| T |  Represents the first character of a time block.            |
| S |  Skips the data block below the symbol when parsing data.   |
| > |  Represents any character in a data block.                  |
| * |  Represents a blank space between data blocks.              |

## Limits
### Tips
#### csvtool
#### split
#### Import Macros
# Lookup Tables
# 3-D Ranges
# Data Queries
## Criteria
# Linked Files
