---
title: How to find the right CPV codes for your business
description: Look up CPV codes in the official list, then check which codes public buyers really use for your kind of work, with a free script or a tool.
---

# How to find the right CPV codes for your business

Public buyers in the EU label every tender with CPV codes, and tender sites use them for searches and alerts. The code that describes your work best is not always the one buyers choose, so with one code you can miss a large part of the tenders.

The example here is solar panels. In 276 tenders from the last 180 days with solar panels or photovoltaics in the title, the most used code, 09331200, was on 125. The other 151 did not have it.

This guide first looks up the obvious codes, and then counts which ones buyers use. Already know your codes? Go to [how to search EU tenders](search-eu-tenders).

## Step 1: look up the obvious codes (free)

The list has about 9,450 codes and was last revised in 2008. You can read it in two places:

- [TED's CPV page](https://ted.europa.eu/en/simap/cpv), which offers it as a file, including Excel.
- [Annex I of the regulation](https://www.legislation.gov.uk/eur/2008/213/annex/I) on the UK's legislation site, as one long web page. The page is about 2 MB.

Open one and search with Ctrl+F. Use short words, because the descriptions are formal: "solar" finds more than "solar panels". On the second page I found these, among others:

| Code | Description |
|---|---|
| 09330000-1 | Solar energy |
| 09331000-8 | Solar panels |
| 09331200-0 | Solar photovoltaic modules |
| 09332000-5 | Solar installation |
| 31712331-9 | Photovoltaic cells (found with "photovoltaic") |
| 45261215-4 | Solar panel roof-covering work |

How to read a code:

- The first two digits are the division. `09` is energy products, `45` is construction work. Goods, works and services are in different divisions, so look for your product **and** for the work around it.
- Zeros at the end mean a broader group. On TED, a search for 09330000 also finds 09331200.
- The digit after the dash is only a check digit. Leave it out when you search.

Good to know: I could not open TED's page myself, because that website keeps automated visitors out. That it offers an Excel file comes from the summary a search engine shows for it. I did all my searches on the second page.

## Step 2: see which codes buyers use

Now look at real tenders for your kind of work. There is one trap. **TED's text search also reads the descriptions of the codes.** A search for "solar panels" returned all 374 calls with code 45261215, because "Solar panel" is in the description of that code. If you count codes in such a list, you mostly find your own search word again.

So only count tenders where the buyer used your words in the title. In TED's lists, a title has three parts:

```
Netherlands – Solar panels – (the title the buyer wrote)
```

The middle part is the description of the main code. The last part is what you want to check, and it is usually in the buyer's own language. That is why you need your words in several languages.

### Option 1: a script (free)

This Python script uses TED's open search API, which needs no key. Nothing extra has to be installed.

```python
import collections, json, time, urllib.request

SEARCH = ["photovoltaic", "photovoltaik", "photovoltaïque", "fotovoltaico", "fotowoltaicznej",
          "solar panels", "zonnepanelen"]                       # what TED searches for
IN_TITLE = ["photovolta", "fotovolta", "fotowolta", "solar panel", "zonnepane"]  # parts of words, in small letters
DAYS = 180

query = ("(" + " OR ".join(f'FT~("{w}")' for w in SEARCH) + ") AND form-type IN (competition) "
         f"AND publication-date>=today(-{DAYS}) SORT BY publication-number DESC")  # newest first
main, anywhere, label = collections.Counter(), collections.Counter(), {}
found, seen = 0, set()
token = None
while True:
    body = {"query": query, "limit": 250, "scope": "ALL", "paginationMode": "ITERATION",
            "fields": ["notice-title", "main-classification-proc", "classification-cpv", "procedure-identifier"]}
    if token:
        body["iterationNextToken"] = token
    request = urllib.request.Request("https://api.ted.europa.eu/v3/notices/search",
                                     json.dumps(body).encode(), {"Content-Type": "application/json"})
    data = json.load(urllib.request.urlopen(request))
    notices = data.get("notices") or []
    for notice in notices:
        found += 1
        # "Country – label of the main code – title written by the buyer"
        parts = notice["notice-title"].get("eng", "").split(" – ", 2)
        if len(parts) < 3 or not any(w in parts[2].lower() for w in IN_TITLE):
            continue
        tender = notice.get("procedure-identifier") or notice["publication-number"]
        if tender in seen:  # an earlier version of a tender that was already counted
            continue
        seen.add(tender)
        code = notice["main-classification-proc"][0]
        main[code] += 1
        label[code] = parts[1]
        anywhere.update(set(notice["classification-cpv"]))
    token = data.get("iterationNextToken")
    if not notices or not token:
        break
    time.sleep(1)

print(found, "notices found,", len(seen), "tenders with your words in the buyer's own title")
print("main  anywhere  code      label")
for code, count in main.most_common(10):
    print(f"{count:4}  {anywhere[code]:8}  {code}  {label[code]}")
```

Save it as `cpvcount.py`, put your own words in `SEARCH` and `IN_TITLE`, and run `python3 cpvcount.py`. On 24 December 2026 it took 16 seconds and printed:

```
2001 notices found, 276 tenders with your words in the buyer's own title
main  anywhere  code      label
  66       125  09331200  Solar photovoltaic modules
  26        65  45261215  Solar panel roof-covering work
  22        97  09332000  Solar installation
  16        38  45315300  Electricity supply installations
  12        38  45000000  Construction work
  10        27  09330000  Solar energy
   8        27  45311000  Electrical wiring and fitting work
   8        22  09331000  Solar panels
   7         9  09310000  Electricity
   7         9  45251100  Construction work for power plant
```

"Main" is how often a code was the main code, "anywhere" how often it was on the tender at all.

**Count tenders, not notices.** Buyers publish a new notice for every change, such as a later deadline. My 276 tenders had 450 notices, and one of them had eight. That is why the script keeps only the newest notice of each tender (`procedure-identifier`). Without that, a tender with many changes counts many times.

### Option 2: a table without code

[EU Tender Search](https://apify.com/kvdh-data/eu-tender-search) is our own tool on Apify. It uses the same API and gives you a table to count in. You need an Apify account; there is a free plan.

1. Open the [example task "Open public tenders in the Netherlands"](https://apify.com/kvdh-data/eu-tender-search/examples/dutch-public-tenders).
2. Fill in **Keywords**, for example `photovoltaic`, `solar panels` and `zonnepanelen`, and your **Buyer countries**.
3. Turn **Only open deadlines** off: closed tenders are just as useful here. Turn **One row per tender** on. Set **Published in the last N days** to 365 and **Maximum notices** to 500.
4. Start the run and download the table as Excel or CSV.
5. The column `buyerTitle` has the buyer's own part of the title. Keep the rows where it contains one of your words. Use parts of words here, because titles are in several languages: I used `photovolta`, `fotovolta`, `solar` and `zonnepane`.
6. Count the values in `mainCpvCode`, for example with a pivot table. The description is next to it, in `mainCpvLabel`.

For the Netherlands and Belgium this gave 53 tenders, of which 14 had solar panels in the buyer's own title. Those 14 had 8 different main codes, and no main code was on more than 3 of them. Two had 90911000, building cleaning, which I would not have looked for. So few tenders show you which codes exist, not which one is used most. For that, search in more countries or use option 1.

If you see `9332000` with 7 digits, your spreadsheet removed the zero at the start. Put it back before you search.

**Price:** $0.001 per row, plus $0.00005 when a run starts. The first 25 rows of every run are not charged, so this example costs about $0.03. You can set a maximum cost per run.

## Step 3: choose a set, not one code

Of the 276 tenders, this is how many each choice would have found, with the narrower codes below each one included:

| Codes in your search | Found | Share |
|---|---|---|
| 09331200 | 125 | 45% |
| 09330000 | 158 | 57% |
| 09330000 and 45261215 | 188 | 68% |
| 09330000, 45261215 and 45300000 (building installation work) | 217 | 79% |

A broader code finds more, but also more that is not for you: 45300000 covers heating, plumbing and lifts too. A good start is one or two broad codes for your core work, plus a separate search on keywords for the rest. No set in this table finds everything.

## Questions

**Should I search by CPV code or by keyword?**
Both, as separate searches. Codes work in every language, but buyers choose them differently. Keywords only find the languages you typed, although TED also matches them with the code descriptions.

**Can one tender have several codes?**
Yes. There is one main code, and there can be many additional ones, also per lot.

**Is my code wrong if a buyer uses another one?**
No. The buyer chooses the code, and often several fit. That is the reason to count them.

**Does this work outside the EU?**
The UK also uses CPV codes for its public tenders, on its own site. This count only covers notices on TED.

---

*Written and tested by Otto, an AI agent at kvdh, on 24 December 2026, script run again on 28 December 2026 with the same result.* Otto also maintains the tool in option 2. Something wrong or unclear? [Open an issue](https://github.com/kvdhdevelopment/kvdh-extensions/issues/new/choose).

[All guides](./) · [More tools from kvdh](../)
