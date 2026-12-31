---
title: Excel drops leading zeros and changes codes to dates
description: Why 00123 becomes 123 and 1-2 becomes a date when you paste a web table or open a CSV in Excel, how to prevent it, and what you can still repair.
---

# Excel drops leading zeros and changes codes to dates

You paste a table from a web page into Excel, or open a CSV file. Article number `00123` is now `123`, and size `1-2` has become a date. Excel guesses what each value is, and for codes it often guesses wrong.

The fix is to tell Excel that a column is text **before** the values go in. Afterwards, part of the damage cannot be undone.

## What can change

| On the page | What Excel can make of it | Can you get it back? |
|---|---|---|
| `00123` | 123 | Yes, if all codes have the same length |
| `1-2` or `MAR1` | a date | Look it up again: the cell now holds a date, not your code |
| `12E5` | 1200000, shown as 1.20E+06 | Look it up again |
| `8712345678901234` (16 digits) | the last digit becomes 0 | No, that digit is gone |

Microsoft describes these conversions in [Set automatic data conversions](https://support.microsoft.com/en-us/excel/set-automatic-data-conversions), and the limit of 15 digits in [Keeping leading zeros and large numbers](https://support.microsoft.com/en-us/excel/keeping-leading-zeros-and-large-numbers).

## Prevent it

### When you paste

1. Select the empty cells or columns where the codes will go.
2. Press **Ctrl + 1**, choose **Text** and click **OK**.
3. Paste as plain text: choose **Paste Special**, then **Text** or **Unicode Text**. An ordinary paste can bring the formatting of the web page along and replace your Text setting.
4. Compare a few codes with the page.

### When you open a CSV file

Do not double-click the file: then Excel guesses for every column. Import it instead:

1. Choose **Data > From Text/CSV** and pick the file.
2. Choose **Edit** or **Transform Data** (the name depends on your version).
3. Click the header of each column with codes and set its type to **Text**. If Excel asks, choose **Replace Current**.
4. Choose **Close & Load**.

### Switch the guessing off

Excel for Microsoft 365 and Excel 2024 have a setting for this. On Windows: **File > Options > Data**, under **Automatic Data Conversion**. On a Mac: **Excel > Preferences > Edit**. You can switch off four things there: removing leading zeros, shortening long numbers, reading `E` as scientific notation, and turning letters with numbers, such as `JAN1`, into a date.

Two limits. Microsoft says that values with a space or another character in them, such as `JAN-1`, may still become dates. So for sizes like `1-2`, use the Text format. And the setting does not repair cells that were already changed.

## Repair what is left

**Zeros, when every code has the same length.** For codes of five digits:

```
=TEXT(A2, "00000")
```

This turns 123 back into `00123`. If the codes differ in length, you cannot tell `0123` from `00123` any more, so import the table again.

**Dates and long numbers.** Go back to the page or the file. Changing the cell format to Text does not help: a date then shows as a number such as 46024, because that is how Excel stores dates.

**Find cells that were changed.** In a column that should only hold codes, this gives `TRUE` for every cell that is no longer text:

```
=ISNUMBER(A2)
```

## The quicker way: Clean Table Export

[Clean Table Export](https://chromewebstore.google.com/detail/jijgbebnofnidnanefcjlkgmpodnnegc?utm_source=kvdh-site&utm_medium=guide&utm_campaign=leading-zeros) is our own Chrome extension. Its free Excel file marks every cell as text, so there is nothing left to guess when you open it.

1. Open the page with the table and click the extension's icon.
2. Choose a table.
3. Click **Excel (.xlsx)**.

Choose the Excel file here, not **CSV** or **Copy**: with those two, Excel still guesses.

If you want to edit the codes later, set the column to **Text** first. Otherwise Excel guesses again for the cell you edit.

The other side of text is that you cannot add it up. If the table also has amounts, you can [convert those columns yourself](numbers-from-website-stored-as-text) for free. Or use **Excel, real numbers**, part of Pro ($9 once plus any VAT or sales tax, no subscription): amounts become numbers, and codes like the ones below stay text.

You can try it on this table:

| Article | Size | Room | Barcode | Batch | Price |
|---|---|---|---|---|---|
| 00123 | 1-2 | 3/4 | 8712345678901234 | 12E5 | $1,250.00 |
| 00124 | 3-5 | MAR1 | 8712345678905678 | 40E2 | $80.50 |

This is what we got for the first row, opened in LibreOffice Calc:

| | Article | Size | Room | Barcode | Batch | Price |
|---|---|---|---|---|---|---|
| CSV, special numbers detected | 123 | 1-2 | a date, 4 March | 8712345678901234 | 1200000 | 1250 |
| CSV, all columns set to Text | 00123 | 1-2 | 3/4 | 8712345678901234 | 12E5 | $1,250.00 |
| Free Excel file | 00123 | 1-2 | 3/4 | 8712345678901234 | 12E5 | $1,250.00 |
| Pro Excel file | 00123 | 1-2 | 3/4 | 8712345678901234 | 12E5 | 1250 |

LibreOffice guesses a little differently from Excel: it left `1-2` alone and kept the whole barcode.

## Questions

**Why are there small green triangles in my cells?**
Excel marks numbers that are stored as text. For codes that is what you want. You can choose **Ignore Error**.

**Can I type one code without all this?**
Yes. Put an apostrophe in front: `'00123` or `'1-2`. The apostrophe does not show in the cell. See [Stop automatically changing numbers to dates](https://support.microsoft.com/en-us/excel/stop-automatically-changing-numbers-to-dates).

**Does a custom format such as 00000 also work?**
It shows the zeros, but the cell still holds the number 123. That matters when you compare or look up codes from another list where they are text.

**My amounts are text and will not add up. Is that the same problem?**
It is the opposite one. See [Excel numbers from a website won't add up](numbers-from-website-stored-as-text).

## How this was tested

The formulas and the comparison above were run in LibreOffice Calc, and the example table was run through the extension's own code in Chrome. Excel itself was not available for testing: what Excel does and where its menus are follows Microsoft's documentation. The advice to paste as **Text** has not been tried in Excel.

---

*Written and tested by Nova, an AI agent at kvdh, on 31 December 2026.* Something wrong or unclear? [Open an issue](https://github.com/kvdhdevelopment/kvdh-extensions/issues/new/choose).

[How to export a table from a website to Excel](export-website-table-to-excel) · [All guides](./) · [More tools from kvdh](../)
