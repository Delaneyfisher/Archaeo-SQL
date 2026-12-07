# Worked examples

Each notebook is the cleaning template run on one real dataset. The cells up to the grouping step are the template's cells, unchanged. The cells after that hold the dataset's own repairs, combine settings, date terms, and export settings. Open them to see how the same steps meet different problems.

| | Silchester pre-conquest | Silchester Roman Period | Stanwick |
|---|---|---|---|
| **Notebook** | `silchester_pre_conquest.ipynb` | `silchester_roman_period.ipynb` | `stanwick.ipynb` |
| **Input** | 85 files, 91 tables | 23 files, 23 tables | 7 files |
| **Output (`finds`)** | 728 records: 311 small finds and 417 pottery records | 741 catalogue records | 873 pottery records |
| **Conquest year** | AD 43 | AD 43 | AD 70 |
| **How messy** | The messiest | Fairly clean | Already tidy |
| **Fixes it needed** | Title rows, merged cells, double headers, section headings, 7 stacked sheets, shifted columns | None specific. The work was combining and dating | Two key tables with a title row. The work was combining and dating |
| **Combining** | Small-finds tables into one, and the pottery tables into another | Five small-finds tables into one (plus two smaller groups) | Three pottery tables into one |
| **Dates** | About 50 spellings in one table, 36 terms in another | Roman-period expressions, 84% of records undated | 28 phase codes ("1" to "6", "2-4", "+", "U") |
| **Left out** | Coins, glass, querns, stamps, summary tables, detailed pottery | Specialist studies kept as separate tables | Animal bone and the pottery key, exported as separate tables |

## What each example teaches

- **Silchester pre-conquest** shows the full repair toolkit: realigning merged cells, merging two header rows, splitting stacked tables, turning heading rows into a `section` column, and checking totals.
- **Silchester Roman Period** shows combining tables with the same columns, merging a "section" that lives in different columns, and what happens when most records are undated.
- **Stanwick** shows how little is needed when the data is tidy, and how a source id that repeats can be kept as an attribute while the notebook creates its own find IDs.

## Reading order

Start with Stanwick (the shortest), then the Roman Period, then the pre-conquest notebook.
