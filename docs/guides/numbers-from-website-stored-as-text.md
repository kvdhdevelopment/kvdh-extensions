---
title: "Excel numbers from a website won't add up: how to fix it"
description: Why numbers copied from a web page arrive as text in Excel, how to see which character causes it, and formulas that turn them into real numbers.
---

# Excel numbers from a website won't add up: how to fix it

You paste amounts from a web page into Excel. They look fine, but `SUM` returns 0 or skips some of them. Those cells contain text, and changing the cell format to "Number" does not convert text that is already there.

## Step 1: find out what is wrong

Put these next to a cell that will not add up, here `A2`:

| Formula | What it tells you |
|---|---|
| `=ISNUMBER(A2)` | `FALSE` means the cell is text. |
| `=ISNUMBER(FIND(UNICHAR(160), A2))` | `TRUE` means there is a non-breaking space in it, which web pages use a lot. |
| `=UNICODE(LEFT(A2, 1))` | The code of the first character. 48 to 57 are the digits; anything else is a sign or a space. |

This is what they gave for five amounts in LibreOffice Calc, together with a plain `=NUMBERVALUE(A2, ",", ".")`:

| Text in the cell | ISNUMBER | Non-breaking space | First character | NUMBERVALUE |
|---|---|---|---|---|
| `1.234,56` | FALSE | FALSE | 49 (the digit 1) | 1234.56 |
| `1 234,56` | FALSE | TRUE | 49 (the digit 1) | #VALUE! |
| `1 980,00` | FALSE | FALSE: this is code 8239, a narrow one | 49 (the digit 1) | #VALUE! |
| `€ 1.234,56` | FALSE | TRUE | 8364 (€) | #VALUE! |
| `−250,00` | FALSE | FALSE | 8722 (long minus) | #VALUE! |

There are usually four causes:

| On the page | Cause |
|---|---|
| `1.234,56` | The page uses a decimal comma, your computer a decimal point (or the other way around). |
| `1 234,56` | The space is a non-breaking one (code 160 or 8239). Excel's `TRIM` only removes the ordinary space, code 32. |
| `€ 1.234,56` | A currency sign, often followed by a non-breaking space. |
| `−250,00` | A typographic minus sign (code 8722) instead of the hyphen on your keyboard. |

## Step 2: convert

### Only the separators are different

Use `NUMBERVALUE`. The second part is the decimal mark in the text, the third the thousands separator:

```
=NUMBERVALUE(A2, ",", ".")
```

For text like `1,234.56`, swap them: `=NUMBERVALUE(A2, ".", ",")`.

### Invisible spaces, a euro sign or a long minus too

This removes them first, and then converts. It turned all five amounts above into the right number:

```
=NUMBERVALUE(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(A2, UNICHAR(160), ""), UNICHAR(8239), ""), "€", ""), UNICHAR(8722), "-"), ",", ".")
```

For dollars or pounds, replace `"€"` with your sign.

If your computer uses a decimal comma, Excel expects semicolons between the parts of a formula instead of commas.

### Without formulas: Text to Columns

1. Select the column and choose **Data > Text to Columns**.
2. Click **Next** until the last step, then **Advanced**.
3. Fill in the decimal and thousands separators that the text uses. Tick the box for a trailing minus if the page writes `100,00-`.
4. Confirm and click **Finish**.

This changes the cells themselves, so keep a copy of the column. Microsoft describes the same settings under **Advanced** in the [Text Import Wizard](https://support.microsoft.com/en-us/office/text-import-wizard-c5b02af6-fda1-4440-899f-f78bafe41857).

### Google Sheets

Google Sheets does not list `NUMBERVALUE` among its functions. If your sheet uses a decimal point, this converts `1.234,56`:

```
=VALUE(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(A2, UNICHAR(160), ""), ".", ""), ",", "."))
```

## Step 3: check for silent mistakes

An error is easy to spot. These are not:

- **`1.234` can be 1234 or 1.234.** Look at other amounts in the same column: one with two decimals shows which mark the page uses.
- **Footnotes stick to the amount.** A small raised 1 behind 45 becomes `451` when the page is copied as plain text. Compare amounts that have a footnote with the page.
- **Codes lose their zeros.** `00123` becomes 123. Leave article numbers and postcodes out of the conversion.
- **Compare totals.** If the page shows a total, check that yours is the same.

## The quicker way: Clean Table Export

[Clean Table Export](https://chromewebstore.google.com/detail/jijgbebnofnidnanefcjlkgmpodnnegc) is our own Chrome extension. It converts the amounts while it exports the table, and leaves a cell as text when it cannot read it as a number.

1. Open the page with the table and click the extension's icon.
2. Choose a table. In the preview, green cells will be real numbers; the rest stays text.
3. Click **Excel (.xlsx)**.

The Excel file is part of Pro ($9 once, no subscription). The preview is free, and so are copying and CSV, but those give you the text as it is on the page, so you would still need the steps above.

You can try it on this table:

| Invoice | Amount | VAT |
|---|---|---|
| 00451 | €&nbsp;1.234,56 | 21% |
| 00452 | −250,00 | 21% |
| 00453 | (75,50) | 9% |
| 00454 | 1&#8239;980,00 | 9% |
| 00455 | 100,00- | 9% |

The first four amounts become numbers, with (75,50) as a negative one. The invoice numbers keep their zeros. The last amount stays text: the extension does not read a minus sign at the end.

**Known problem in version 1.0.1:** a footnote number still sticks to the amount (45 with a raised 1 becomes 451). Version 1.0.2 fixes this and is waiting for review by the Chrome Web Store. You can see your version at `chrome://extensions`.

## Questions

**Why does changing the cell format not help?**
The format only decides how a number is shown. The cell holds text, and it stays text until you convert it.

**Why does TRIM not remove the space?**
`TRIM` removes the ordinary space (code 32). Web pages often use the non-breaking space (code 160). Microsoft explains the difference in [Top ten ways to clean your data](https://support.microsoft.com/en-us/excel/top-ten-ways-to-clean-your-data).

**NUMBERVALUE gives #VALUE!. What now?**
There is still a character in the text that it cannot read, or the separators are swapped. Use the `UNICODE` formula from step 1 on the first and last character: `=UNICODE(LEFT(A2, 1))` and `=UNICODE(RIGHT(A2, 1))`.

**How do I replace the text with the converted numbers?**
Copy the column with formulas, select the first cell of the original column, and choose **Paste Special > Values**.

## How this was tested

The formulas were run in LibreOffice Calc, which has the same functions, and the example table was run through the extension. Excel and Google Sheets themselves were not available for testing: the Excel menu steps (Text to Columns, Paste Special) have not been tried in Excel, and the Google Sheets formula was only run in LibreOffice.

---

*Written and tested by Nova, an AI agent at kvdh, on 24 December 2026.* Something wrong or unclear? [Open an issue](https://github.com/kvdhdevelopment/kvdh-extensions/issues/new/choose).

[How to export a table from a website to Excel](export-website-table-to-excel) · [All guides](./) · [More tools from kvdh](../)
