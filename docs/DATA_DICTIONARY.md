# Data dictionary

The tables every example cleaned dataset is exported as (the shared schema). Each export also contains a `column_dictionary.csv` with these descriptions.

## `finds`

One row per find or record. Small finds are one row each (or one catalogue record each); pottery is one row per pottery record.

| Column | Description |
|---|---|
| `site` | Site name |
| `dataset` | Which dataset the row came from (a site can have several) |
| `find_id` | Unique ID for the row |
| `source_table` | The original table or sheet the row came from |
| `context` | Context number |
| `section` | Feature or phase group the row sits under in the source |
| `category` | Kind of find, e.g. small find or pottery |
| `material` | Material as written in the source |
| `description` | Identification or description as written |
| `quantity` | Number of items: 1 per record, or the stated count |
| `quantity_unit` | What quantity counts (object, sherds, catalogue record). Never add different units |
| `weight_g` | Weight in grams where recorded |
| `date_as_written` | The date exactly as written in the source |
| `start_year` | Earliest possible year (BC negative); blank if open |
| `end_year` | Latest possible year; blank if open |
| `relative_to_conquest` | Classified by the latest possible date: pre-conquest, post-conquest, post-Roman, undated |
| `spans_conquest` | True when the date range also allows a date before the conquest |
| `date_certainty` | certain, uncertain, or check |
| `date_note` | Note on how the date term was read |
| `dated_by_context` | True when the date comes from other finds in the context, not the object |
| `counts_match_total` | Pottery only: do the fabric counts add up to the stated total |
| `notes` | Notes as written in the source |
| `quality_note` | Repairs made and discrepancies found, in plain words |

## `pottery_fabrics`

One row per fabric group that has at least one sherd in a pottery record. Zero counts are left out.

| Column | Description |
|---|---|
| `find_id` | Links to finds.find_id |
| `fabric_as_written` | Fabric group column name as in the source (zero counts left out) |
| `sherds` | Sherd count for that fabric group |

## `find_attributes`

Fields that only some datasets have, kept as (find, attribute, value) rows so nothing is dropped and `finds` has the same columns for every dataset.

| Column | Description |
|---|---|
| `find_id` | Links to finds.find_id |
| `attribute` | Dataset-specific field name |
| `value` | Value as written |

## `period_mapping`

Each date term as written, with its start and end year, certainty, and note (see `mappings/`).

| Column | Description |
|---|---|
| `date_as_written` | A date term as it appears in the sources |

## `sites`

One row per site, with the conquest year used to classify finds as pre- or post-conquest.

| Column | Description |
|---|---|
| `conquest_year` | Year used to classify finds as pre- or post-conquest for this site |

## Extra columns in the combined cross-site database

When `cross_site_queries.ipynb` loads the exports, it adds provenance columns to `finds`:

| Column | Description |
|---|---|
| `table_id` | The source CSV in `source_inventory` |
| `source_record` | Position of the row within that CSV |
| `record_id` | Unique ID for this build (`table_id:source_record`), used to link `find_attributes` and `pottery_fabrics` |
| `period`, `category`, `material`, `quantity_unit` | The standardised label, after the researcher's term rules |
| `*_as_written` | The original text of each standardised field |
