# Archaeo-SQL
A repository for our High-Risk Project (TBU)

# Integrating Romano-British Site Data with SQL

This project uses SQL to clean, standardize, and combine artifact data from several Romano-British excavation sites, found through the ARIADNEplus catalogue, so that questions can be asked across sites that no single dataset could answer. It demonstrates an approach for archaeologists with little database training, and it documents the problems that come up when data recorded under different systems is brought together. It is a demonstration, not a general-purpose tool.

Authors: [Name 1], [Name 2]
Course: [Course name, university, term]

## Why this exists

Archaeological excavations produce large amounts of data, but each site records it differently, and most archaeologists receive little training in database methods. Catalogues such as ARIADNEplus make datasets easier to find, but they work at the level of metadata and do not merge the records inside the datasets. This repository shows one way to do that merging with SQL, with every cleaning decision documented.

## Goals

1. Standardize inconsistent terminology across sites
2. Integrate datasets from multiple sites into one schema
3. Document the combined data (source and original value for every row)
4. Demonstrate reuse with cross-site queries
5. Make the process easy for others to follow

## How the sites were chosen

Candidate datasets were found with the ARIADNEplus portal (https://portal.ariadne-infrastructure.eu) using filters for time period, subject, and place. Each candidate was then checked for usable tables, links between finds and contexts, period information, and reuse terms.

| Site | Contractor | Source link or DOI | Tables used |
|---|---|---|---|
| [Site 1] | [ ] | [ ] | [ ] |
| [Site 2] | [ ] | [ ] | [ ] |
| [Site 3] | [ ] | [ ] | [ ] |

## Getting the data

The raw data is **not** stored in this repository, because reuse terms differ between datasets. See [data/README.md](data/README.md) for download links and where to place the files on your computer.

## What you need

- [SQLite and DB Browser for SQLite, or the tool you choose]
- [Any other requirement, for example Python and Colab for the notebook]

## How to run it

Run the scripts in `scripts/` in this order:

1. `01_create_schema.sql` creates the common tables
2. `02_load_[site].sql` loads each site's raw tables (one script per site)
3. `03_clean_terms.sql` standardizes periods, materials, and categories using the mapping tables
4. `04_cross_site_queries.sql` runs the comparison queries

[Add one sentence on how to run a script in your chosen tool.]

## Example

Question: [for example, how does the share of Roman-style pottery compare across sites by period?]

```sql
-- [paste the query here]
```

Result: [short description or small table]

## Repository structure

| Folder | Contents |
|---|---|
| `scripts/` | Numbered SQL files, in run order |
| `mappings/` | CSV lookup tables mapping each site's terms to standard terms |
| `docs/` | Data dictionary, failures log, and notes on assumptions |
| `data/` | Download instructions only, no raw files |
| `results/` | Saved query outputs and charts |

## Known limitations

- Mappings are specific to these sites and will need adapting for others
- [Sample-size limits, for example small Iron Age assemblages at some sites]
- [Artifact types available only as PDF reports are not included]
- [Measures that cannot be compared, for example sherd counts versus weights]

## Sources and credits

- [Site 1: author or organization, year, title, DOI]
- [Site 2: author or organization, year, title, DOI]
- [Site 3: author or organization, year, title, DOI]
- ARIADNEplus, used to discover the datasets: https://portal.ariadne-infrastructure.eu

## License

Code and mapping tables: MIT License (see LICENSE). The source data remains under the license of the dataset it came from; see the links above.
