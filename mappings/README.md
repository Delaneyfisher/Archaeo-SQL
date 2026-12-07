# Example Date mappings

Dates in archaeological spreadsheets are free text ("pre-conq", "C1", "a.d. 25-60", "4/5"). Each notebook maps every date term it finds to a **start year and end year** (BC is negative), with a certainty and a note:

| File | Dataset |
|---|---|
| `[silchester_pre_conquest_period_mapping.zip](https://github.com/user-attachments/files/35960932/silchester_pre_conquest_period_mapping.zip)`| Silchester pre-conquest |
| `[silchester_roman_period_period_mapping.zip](https://github.com/user-attachments/files/35960961/silchester_roman_period_period_mapping.zip)` | Silchester Roman Period |
| `[stanwick_period_mapping.zip](https://github.com/user-attachments/files/35960988/stanwick_period_mapping.zip)` | Stanwick |

## Columns

| Column | Meaning |
|---|---|
| `date_as_written` | The term exactly as it appears in the source |
| `start_year` | Earliest possible year (blank if open) |
| `end_year` | Latest possible year (blank if open) |
| `certainty` | `certain`, `uncertain`, or `check` (our reading needs a second look) |
| `note` | How we read the term |
| `relative_to_conquest` | `pre-conquest`, `post-conquest`, `post-Roman`, or `undated`, using that dataset's conquest year |
| `spans_conquest` | True when the range could also start before the conquest |

## The rule

A find is classified by its **latest possible date**: pre-conquest if that year is before the site's conquest year, post-conquest if it is later or has no upper limit, undated if there is no usable year. TODO: state whether a range ending exactly on the conquest year counts as pre- or post-conquest, and use the same rule in every notebook.

## Reading the files

These are interpretations, not facts. Every term marked `check` is a judgement call by the team and is open to correction.
