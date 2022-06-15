#### Q. How do you make headings a different color?

There was a common trick among 1-2-3 users to mark a range _Unprotected_ using `/Range Unprot`, which highlights the range. 1-2-3 support more formatting options internally, but most are only visible when printing. This could be improved in future.

#### Q. How do I import external data, like stock prices?

You can import CSV data using `/File Import Numbers`, and even automate this with a [Keystroke Macro](https://github.com/taviso/123elf/wiki/Getting-Started#macros).

Alternatively, you can write a macro that runs commands and reads the output. I use a macro like this to fetch stock prices (simplified):

```
{SYSTEM "stocks.sh GOOGL > /tmp/stockprice.txt"}
{OPEN "/tmp/stockprice.txt", "r"}
{READLN C1}
{CLOSE}
```

`stocks.sh` is just a shell script like this:

```bash
#!/bin/bash

declare api="https://query1.finance.yahoo.com/v7/finance/quote"
declare filter=".quoteResponse.result[].regularMarketPrice"

curl -s "${api}?symbols=${1:-^GSPC}" | jq -r "${filter}"
```

If you want to see a sample worksheet with this setup, I have an example here.

See Also, [AutoExec macros](https://github.com/taviso/123elf/wiki/Getting-Started#autoexec-macros).

#### Q. Why does my macro stop working after `{OPEN}` or `{IF}`?

Some macro commands automatically advance the cell the macro is reading from, so you can't have one cell that contains more commands after `{OPEN}`. You can simply put the next part of the macro in the next row, which should be part of the same range.

It's unclear why 1-2-3 does this, but it is intentional and can't be changed now for compatibility.

