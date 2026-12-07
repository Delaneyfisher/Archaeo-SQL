# Cleaning and combining archaeological finds data

> **Working title.** TODO: replace `Delaneyfisher/Archaeo-SQL` in the links below once the repository exists.

A reusable, step-by-step pipeline that turns messy excavation spreadsheets into one clean, comparable database. It was tested on Romano-British finds from **Silchester** (Insula IX, before and after the Roman conquest) and **Stanwick** (North Yorkshire). It shows how archaeologists with no database training can clean data in notebooks, document every decision, and then ask questions across sites with SQL.

[![Open the template in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO/blob/main/notebooks/template_clean_combine_export.ipynb)

## Why this exists

Archaeological data is hard to find, inconsistent, and dirty. Repositories such as ARIADNEplus, the Archaeology Data Service (ADS), and tDAR make datasets discoverable, but the files inside them follow no common schema or vocabulary, and the work of cleaning and integrating them is rarely documented (Nicholson et al. 2023; Huggett 2020). This project is training material for that gap. It shows each step, what went wrong, and how each problem was handled, and provides cleaning templates and code.

## What is in this repository

| Folder | What it holds |
|---|---|
| `notebooks/` | `template_clean_combine_export.ipynb` (start here for a new dataset) and `cross_site_queries.ipynb` (loads the cleaned exports and runs cross-site queries) |
| `examples/` | The template run on three datasets: Silchester pre-conquest, Silchester Roman Period, and Stanwick. See [`examples/README.md`](examples/README.md) |
| `mappings/` | The date-term mappings (each term as written, with its start and end year), one CSV per dataset |
| `docs/` | Data dictionary, business rules, and the database diagram (ERD) |
| `results/` | Saved outputs of the cross-site queries |
| `data/` | Download instructions only. **No raw data is stored here.** See [`data/README.md`](data/README.md) |
| [`FAILURES.md`](FAILURES.md) | What broke, how we found it, and what we did--If you're curious or run into your new problems|

## The pipeline

1. **Formulate a research question** Now what does your research require in terms of data? Are you interested in a certain period or location? Here you lay the groundwork and prepare for the next steps. 
2. **Find datasets.** Search ARIADNEplus or the Archaeology Data Service, then check that a dataset has real tables (not only PDF reports), dated finds, and a context or feature number.
3. **Download and keep the originals.** Raw files are never edited and never redistributed.
4. **Clean the data** Clean each sites data using the provided templates
  5. **Inspect.** Read every file, list its tables and columns, find the real header row, and flag columns with no name.
  6.  **Fix the structure.** Title rows, merged cells, double headers, tables stacked on one sheet, and heading rows inside the data. Each fix is a cell with explicit settings.
  7.  **Combine similar tables.** Group tables by shared columns and stack them. Every row keeps a `source_table` column.
  8.  **Standardise the dates.** Map each date term to a start and end year, and classify each find by its **latest possible date** against the site's conquest year
  9.   **Check and export.** Do the counts add up? Are there duplicates? Repairs and discrepancies are written in `quality_note`. Export in the shared schema.
10. **Build the cross-site database and compare** Use the Cross-site Archaeological Query template to load the each sites daa into one SQLite database and query them together. Units stay distinct.

## Quick start

1. Open [`notebooks/template_clean_combine_export.ipynb`](notebooks/template_clean_combine_export.ipynb) in Google Colab (File, then Save a copy in Drive).
2. Put your dataset's files in a folder named after the site, zip it, and run the notebook from the top.
3. Fill in the cells marked **EDIT**. The optional fix cells do nothing until you give them file names.
4. Download the export zip, repeat for each dataset, then open [`notebooks/cross_site_queries.ipynb`](notebooks/cross_site_queries.ipynb) and upload the exports.

## The example datasets

The archives are the property of their providers and are **not** included here. See [`data/README.md`](data/README.md) for where to download them.

| Dataset | Input | Output (`finds`) | Source |
|---|---|---|---|
| Silchester pre-conquest (Insula IX, Period 0, c. 10 BC to c. AD 43) | 85 files, 91 tables | 728 records (311 small finds, 417 pottery records) | ADS, DOI 10.5284/1046734 |
| Silchester Roman Period (Insula IX, Period 1) | 23 files, 23 tables | 741 catalogue records | ADS, https://doi.org/10.5284/1023596 |
| Stanwick, North Yorkshire (Site 9 pottery and animal bone) | 7 files | 873 pottery records | ADS, https://doi.org/10.5284/1036100 |

## The shared schema

The template automatically identifies similar tables, groups and combines them. The example datasets were combined and exported according to the following schema: `finds` (one row per find or record), `pottery_fabrics` (sherd counts by fabric group), `find_attributes` (dataset-specific fields, so nothing is dropped), `period_mapping`, `sites`, and `column_dictionary`. See [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md), [`docs/BUSINESS_RULES.md`](docs/BUSINESS_RULES.md), and the diagram in `docs/` (TODO: add `docs/erd.jpg`).

Four design decisions run through everything:

- **The source text is never overwritten.** Every date, material, and quantity keeps an "as written" copy.
- **Dates become year ranges.** A find is classified by its latest possible date against its own site's conquest year (Silchester AD 43, Stanwick AD 70). A flag, `spans_conquest`, shows finds whose range could also be earlier.
- **Quantities have units** (object, catalogue record, sherds) and are never added across units.
- **Nothing is fixed silently.** Repairs and discrepancies are recorded and can be queried.

## Cross-site queries

`notebooks/cross_site_queries.ipynb` loads separate datasets into one database and compares across sites and periods. We queried our example sites to compare the composition of finds before and after Roman conquest dates. Results are saved in `results/`.

Our cross site query showed an 18% increase in Cu-Al objects following conquest at Silchester, and a 64.9% decrease in ceramic finds. 

## Known limitations

- **Two sites, three datasets.** This is a tested method, not a general solution. Each new dataset still needs its own settings: header rows, file names for repairs, and date terms. We encourage you to work with an LLM of choice to address new issues. 
- **"Pre-conquest" is not the same event at both sites** (AD 43 at Silchester, AD 70 at Stanwick), so comparisons need care.
- **Many finds are undated.** 625 of the 741 Roman Period records (84%) and 153 of the 311 pre-conquest small finds have no usable date.
- **The date mappings are interpretations.** Terms we were unsure of are marked `check` in the mapping files.
- **Units differ,** so counts of small finds and counts of sherds are never combined.
- **Some source tables were left out** because they did not fit the shared schema: specialist studies (coins, glass, querns, stamps), summary tables, and the detailed pottery tables.
- **32 of 417 pottery records** have fabric counts that do not add up to their stated total. They are flagged, not corrected.

## What failed

The log is in [`FAILURES.md`](FAILURES.md). The main ones:

- Stacked tables put 45% of the rows of one pottery group (385 of 843) in the wrong table.
- Dates were written in about 50 different ways in one table.
- One header was a column short, so 19 of 20 rows failed the totals check.
- Some of our own fixes failed too: a fix applied to a whole workbook made one table worse, and a repair that ran twice duplicated rows.

## References

- François Djindjian. 2020. Big Data and Archaeology. HAS Magazine 1, Big Data and Singularities (June 2020). Humanities, Arts and Society (UNESCO-MOST, CIPSH, Mémoire de l’Avenir). Retrieved October 25, 2026 from https://humanitiesartsandsociety.org/magazine/big-data-and-archaeology/ 
- Nicholson, C. M., Kansa, S. W., Gupta, N., and Fernandez, R. (2023). Will It Ever Be FAIR? *Advances in Archaeological Practice* 11(1): 63-75. https://doi.org/10.1017/aap.2022.40
- Huggett, J. (2020). Is Big Digital Data Different? *Journal of Field Archaeology*. https://www.tandfonline.com/doi/full/10.1080/00934690.2020.1713281
- Colin Haselgrove (2016) Cartimandua's Capital? The late Iron Age royal site at Stanwick, North Yorkshire, fieldwork and analysis 1981-2011. Digital Appendices [data-set]. York: Archaeology Data Service [distributor] https://doi.org/10.5284/1036100
- John R. L. Allen, Rowena Banerjea, Catherine Barnett, Edward Besly, Joanna Bird, Kate Clark, Andre Colonese, Samantha R. Cook, H. E. M. Cool, Oliver Craig, Nina Crummy, Emma Durham, Delphine Frémondeau, Claire Ingrem, Mary Lewis, Lisa Lodwick, Alexandre Lucquin, Sara Machin, Gundula Müldner, Matt Phelps, Mark Robinson, Jane Timby (2020) Silchester Insula IX: The Claudio-Neronian Occupation of the Iron Age Oppidum [data-set]. York: Archaeology Data Service [distributor] https://doi.org/10.5284/1076947
- University of Reading (2018) Late Iron Age Calleva: The Pre-Conquest Occupation at Silchester Insula IX [data-set]. York: Archaeology Data Service [distributor] https://doi.org/10.5284/1046734 (see `data/README.md`).

## AI assistance

Our team utilized agentic AI throughout the project in an iterative process, best described as human-in-the-loop. We used Claude to create the datacleaning templates, and correct them as new problems emerged. There may be problems with your data which our current template can not address--in which case, we would encourage users to work with their LLM of choice to expand the template and address their unique data cleaning needs. 

## Citation, licence, and credits

- **Citation:** see [`CITATION.cff`](CITATION.cff).
- **Licence:** the code and documentation are released under the MIT licence ([`LICENSE`](LICENSE)). The archaeological data keeps its original licence (see `data/README.md`).
- **Authors:** Delaney Fisher, Jimin Song
- **Acknowledgements:** This project was possible thanks to the work of the Archaeology Data Service and the ARIADNE portal. Thank you also to the Society for the Promotion of Roman Studies, the University of Reading, the University of Leicester, Historic England, Dr. Haselgrove, Dr. Fulford, and the excavation teams for curating and publishing their data. Finally, thank you to our professor Dr. Ding, and the Fall 2026 class of INF 385 for their feedback on our project. 
