## What Failed and What We Learned

We documented the failures of the project from its conception to completion. From struggles with finding appropriate sites to cleaning the dataset, each entry says what broke, how we noticed, and what we did. **Nothing was changed silently.** Repairs are recorded in the data (`quality_note`), and the original text is kept.
This log is meant to illustrate the messy and iterative process of querying archaeological data, and provide some takeaways for future users. 

Status: **Solved** (fixed and checked), **Flagged** (the problem is recorded in the data but not corrected), **Left out** (did not fit the shared schema), **Open**.

## 1. Finding the datasets

| What failed | How we found it | What we did | Status |
|---|---|---|---|
| Some sites had excellent data models but no downloads available | Looking for a downloadable file | Dropped it | Left out |
| Some data, particularly specialist reports, were provided as PDFs rather than CSVs | Opening each archive | Chose sites by whether they had real tables | Solved |
| ARIADNEplus catalogues metadata only, and its filters match exact wording, so a hit can be a report or a single record | Searching with and without filters | Wrote a checklist for what makes a dataset usable | Solved |

## 2. Broken data structure

| What failed | Where | How we found it | What we did | Status |
|---|---|---|---|---|
| Title rows above the real headers | More than 40 of 91 pre-conquest tables | Columns named `Unnamed: ...` | Automatic header detection, `peek`, and one manual override | Solved |
| Merged cells shifted values off their headings | Two small-finds files (10 of 21 and 7 of 18 columns unnamed) | A screenshot showed data one column off its header | Realigned by the order of non-empty cells. Two rows with a blank last field were added by hand | Solved |
| Heading rows inside the data ("Pit Group 3", "primary") | 27 of 338 small-finds rows, plus two pottery tables | Rows with no SF number | Turned into a `section` column. Nothing was lost (all 311 SF numbers checked) | Solved |
| Header split over two rows | Two tables | Six unnamed columns in one of them | Merged the two header rows | Solved |
| **Two tables stacked on one sheet** | 7 sheets | The word "Set" appeared in a column of numbers | Split each sheet at its second header. Before the split, **385 of 843 rows (45%)** of one group were in the wrong table | Solved |
| Header one column short | One pottery table | 19 of 20 rows failed the totals check | Relabelled the last four columns | Solved |
| Five pottery rows shifted one or two columns to the right | Two pit-group tables | A number in the `date` column | Moved back where the counts then added up. One row stays flagged | Solved / Flagged |
| Summary tables mixed in with raw tables, with the same header repeated in blocks | Several tables | Repeated-header check | Kept apart from the finds | Left out |
| Colour coding lost on export ("red = Period 1") | One pottery table | A legend row with no matching column | Could not be recovered from the CSV | Open |

## 3. Dates

| What failed | How we found it | What we did | Status |
|---|---|---|---|
| About 50 different date spellings in one pottery table, with at least 10 for plain "pre-conquest" ("pre-conq", "pre-c", "PRE-C") | Counting distinct values | Mapped every term to a start and end year | Solved |
| Dating spread over several columns, including a separate samian date | Reading the unlabelled columns | Kept the original text and mapped the main date | Flagged |
| 36 date terms in the small-finds catalogue, mixing object dates and context dates ("C-N pot in context") | Reading the value list | Added a `dated_by_context` flag | Solved |
| 49% of small finds ("-") and 84% of Roman Period records have no date | Counting | Kept as `undated`, never guessed | Flagged |
| Terms that could be read two ways ("C1" against "Cl", "pre-early conq") | Review | Classified by the latest possible date, with `spans_conquest` marking ranges that could be earlier | Solved |
| Phase codes used instead of dates ("4/5", "2-4", "+", "U") | Stanwick pottery | A 28-term list mapping each code to years | Solved |

## 4. Numbers that did not add up

| What failed | How we found it | What we did | Status |
|---|---|---|---|
| Fabric counts disagree with their row total in **32 of 417 pottery records** | Totals check | Flagged each in `quality_note`. Counts were not changed | Flagged |
| Total, empty, and note rows counted as finds | Rows with no context | Separated them and kept the totals as a check | Solved |
| A table's own total row disagrees with its finds: eight tables agree exactly, three are explained (subtotals, three finds listed below the total, a wrong printed total), seven are unexplained | Comparing each total row with the sum of its rows | Documented | Flagged |
| A combined file repeated two other pit groups (12 shared keys, one value revised) | Duplicate check across sources | Kept the more complete originals | Solved |
| A source `id` repeats across Stanwick tables | Duplicate-key check | Running numbers for find IDs, with the source `id` kept as an attribute | Solved |
| A blank-header column turned out to be a pit group label, and a stray "13" sat inside two fabric counts | Totals check by column | Treated as a label and flagged | Flagged |
| Different fabric schemes inside one site (sigillata, FW, F1, GR, ALH, BB1 against Sam/Arr, FW (imp), FW (oth)) | A table that would not group | Kept the fabric columns as written | Flagged |
| An isolated table (the coin comparison) with minimal data, missing metadata, and no join keys | Trying to link it to other tables | Left out | Left out |

## 5. Our own mistakes

| What failed | How we found it | What we learned |
|---|---|---|
| A header fix applied to a whole workbook made one table worse (33% to 61% unnamed) and broke a good sheet | The unnamed-column summary after the change | Apply each fix to **one sheet at a time** and compare before and after |
| A repair cell that ran twice duplicated rows (19 and 50 rows instead of 18 and 49) | Row counts against the source | Make every repair safe to run again |
| A first CSV reader loaded a file with a title line as one column | Testing on sample files | Read files as plain grids and test on messy samples first |
| Old, file-specific cells mixed with the template's cells in an example notebook, one of them in the wrong order | Running the notebook top to bottom | Run every notebook from a clean start before committing it |

## 6. The cross-site stage

| What failed | How we found it | What we did | Status |
|---|---|---|---|
| "Pre-conquest" labels came from three exports with different rules and conquest years | Reading the three mappings | Recompute from start year, end year, and each site's conquest year | Open |
| A pre/post chart showed pottery falling by 65 points, which only reflected which datasets contained pottery | Asking why one category dominated | Compare like with like: pottery sherds across sites | Open |
| A join duplicated attributes whenever a find had several fabric rows | Reading the output | Aggregate the child tables before joining | Open |

## What we would tell the next team

1. **Open every file before you plan.** Almost every structural problem was visible in the first few rows.
2. **Keep the original and add the interpretation.** The as-written text let us change our minds about dates without losing anything.
3. **Check totals.** A single "do the parts add up" check found shifted columns, stray labels, and wrong totals.
4. **Make every fix safe to repeat,** and apply it to one table at a time.
5. **Do not compare counts of different things.** Objects, catalogue records, and sherds are different units.
