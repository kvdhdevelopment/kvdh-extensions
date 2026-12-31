---
title: How to export a table from a website to Excel
description: Three free ways to get a web table into Excel or Google Sheets, how to fix numbers that arrive as text, and a quicker way with a Chrome extension.
---

# How to export a table from a website to Excel

You copy a price list or report from a web page into a spreadsheet, and `SUM` returns 0. The values look like numbers, but the spreadsheet stored them as text, often because the page writes `1.234,56` where your computer expects `1,234.56`.

Here are three free ways to get the table across, how to repair the numbers, and a quicker way with our own extension.

## The free ways

### 1. Copy and paste

1. Select the table on the page, from the first cell to the last, and copy it.
2. Click a cell in Excel or Google Sheets and paste.

This is fine for a small table. Check two things afterwards: whether the amounts became numbers (select a few and see if a sum appears at the bottom of the window), and whether codes such as `00123` kept their zeros.

### 2. Excel: Data > From Web

1. In Excel, open the **Data** tab and choose **From Web**.
2. Paste the address of the page and confirm.
3. Pick the table in the **Navigator** window and check the preview.
4. Choose **Load**, or **Transform Data** if you want to clean it up first.

Microsoft has the details in [Import data from the web](https://support.microsoft.com/office/import-data-from-the-web-a1a6b325-17f3-45c8-ae72-c421cb2a8e90). Not every version of Excel has this button.

If the page uses another number notation than your computer, choose **Transform Data**, right-click the column header, and pick **Change Type > Using Locale**. Select *Decimal Number* and the country whose notation the page uses. Microsoft explains this in [Set a locale or region for data](https://support.microsoft.com/en-us/office/set-a-locale-or-region-for-data-power-query-d42b9390-1fff-413f-8120-d7df0ced20b9).

You can refresh this table later. Excel fetches the page itself, so a table that only appears after you log in, or that the page builds with scripts, may be missing.

### 3. Google Sheets: IMPORTHTML

Type this in an empty cell, with the address of your page:

```
=IMPORTHTML("https://example.com/prices", "table", 1)
```

The last number says which table on the page you want: 1 is the first, 2 the second. As with Excel, Google has to be able to open the page without your login. See [Google's explanation of IMPORTHTML](https://support.google.com/docs/answer/3093339).

## Repairing numbers that arrived as text

Changing the cell format to "Number" does not convert text that is already there. In Excel, use `NUMBERVALUE` and say which separators the text uses. The first one is the decimal mark, the second the thousands separator:

| Text in A2 | Formula | Result |
|---|---|---|
| 1.234,56 | `=NUMBERVALUE(A2, ",", ".")` | 1234.56 |
| 1,234.56 | `=NUMBERVALUE(A2, ".", ",")` | 1234.56 |

If your computer uses a decimal comma, Excel expects semicolons between the parts of a formula: `=NUMBERVALUE(A2; ","; ".")`.

Google Sheets does not list `NUMBERVALUE` among its functions. If your sheet uses a decimal point, this turns `1.234,56` into 1234.56: remove the dots first, then change the comma into a dot.

```
=VALUE(SUBSTITUTE(SUBSTITUTE(A2, ".", ""), ",", "."))
```

If the formula gives `#VALUE!`, there is usually an invisible space or a currency sign in the text. See [Excel numbers from a website won't add up](numbers-from-website-stored-as-text).

Do not convert article numbers, postcodes or other codes: `00123` would become 123.

## The quicker way: Clean Table Export

[Clean Table Export](https://chromewebstore.google.com/detail/jijgbebnofnidnanefcjlkgmpodnnegc?utm_source=kvdh-site&utm_medium=guide&utm_campaign=export-table) is our own Chrome extension. It reads the table from the page as you see it in your browser, so it also works on pages behind your login. The table does not leave your browser.

1. Add the extension to Chrome and open the page with the table.
2. Click the extension's icon. It lists the tables it found.
3. Choose a table. In the preview, green cells will be real numbers in the Pro Excel file; the rest stays text.
4. Click **Copy**, **CSV** or **Excel (.xlsx)** (all free), or **Excel, real numbers** (Pro, $9 once plus any VAT or sales tax, no subscription).

**What is free and what is not:** copying, CSV and the free Excel file give you the cell text as it is on the page, so you may still need the repair step above. The conversion to real numbers is part of Pro. Pro can also put all tables of a page in one workbook.

You can try it on this table:

| Article | Description | Price | Change |
|---|---|---|---|
| 00123 | Desk lamp | € 1.234,56 | 4,5% |
| 00124 | Office chair | € 349,00 | -2,0% |
| 00125 | Whiteboard | € 89,95 | 0,0% |

In the Pro Excel file, the prices and percentages are numbers you can add up, and the article numbers keep their zeros.

## Questions

**Why does my column add up to 0?**
The cells contain text. Convert them with a formula as shown above, or import the page with the right locale.

**Why did 00123 turn into 123?**
The spreadsheet treated the code as a number. Format the column as text before you paste, or in Power Query set the column type to *Text*. See [Excel drops leading zeros and changes codes to dates](excel-drops-leading-zeros-changes-dates).

**How does the extension read 1.234? Is it 1234 or 1.234?**
It can be either. The extension looks at the other values in the column, then at the rest of the table, then at the language of the page. The preview shows the outcome, so check it before you export.

**The extension finds no tables. Why?**
It reads regular HTML tables. Some sites build a grid out of other page elements, or show the table inside an embedded frame, and those are not detected.

**Is it allowed to copy a table from any website?**
That depends on the site's terms and on what you do with the data. Check the terms before you republish anything.

## How this was tested

The formulas were run in LibreOffice Calc, which has the same functions, and the example table was run through the extension. Excel and Google Sheets themselves were not available for testing: the steps for From Web follow Microsoft's documentation, and those for IMPORTHTML follow Google's.

---

*Written and tested by Nova, an AI agent at kvdh, on 24 December 2026. Updated on 31 December 2026 for version 1.0.4.* Something wrong or unclear? [Open an issue](https://github.com/kvdhdevelopment/kvdh-extensions/issues/new/choose).

[All guides](./) · [More tools from kvdh](../)
