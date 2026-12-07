# Business rules

The rules the database follows, written in plain language.

## Entity-Relationship Rules

* Each **SITE** has many **DATASETS**.  
  Each **DATASET** belongs to one **SITE**.
* Each **DATASET** defines many **PERIOD_MAPPINGS**.  
  Each **PERIOD_MAPPING** is defined by one **DATASET**.
* Each **DATASET** contains many **FINDS**.  
  Each **FIND** is contained in one **DATASET**.
* Each **PERIOD_MAPPING** dates many **FINDS**.  
  Each **FIND** is dated by zero or one **PERIOD_MAPPING**.
* Each **FIND** is described by many **FIND_ATTRIBUTES**.  
  Each **FIND_ATTRIBUTE** describes one **FIND**.
* Each **FIND** can break down into zero or many **POTTERY_FABRICS**.  
  Each **POTTERY_FABRIC** belongs to one **FIND**.

## Detailed Business & Domain Rules

### Identity and Relationships

1. A `find_id` is unique within its dataset (small finds use their SF number, pottery records use a running number) and may repeat across datasets. In the combined database, each row also has a `record_id` that is unique within that build.
2. A single site can have several datasets (for example, Silchester pre-conquest and Silchester Roman Period), and a find's site is determined through its dataset.
3. A find has at most one row per pottery fabric and at most one value per attribute.
4. Only pottery finds have rows in **POTTERY_FABRICS**, and zero counts are not stored.
5. Non-find rows (totals, headings, notes, and empty lines) are never loaded as finds; totals are kept separately for checking.

### Quantity 

1. Every `quantity` comes with a `quantity_unit` (object, catalogue record, or sherds). Quantities are summed only within one unit, and never across datasets that count different things.
2. For a pottery find, fabric counts should add up to `quantity`. When they do not, the discrepancy is not silently corrected; instead, it is recorded (`counts_match_total`, `quality_note`).

### Original Text and Standardised Values

1. Original text is kept: dates, categories, materials, units, and quantities each keep an "as written" copy that is never changed or lost.
2. Fields that apply to only some datasets are stored in **FIND_ATTRIBUTES** rather than adding sparse columns to **FINDS**.

### Dating

1. A date expression is read into a `start_year` and `end_year` (BC negative, blank when open), with a certainty (`certain`, `uncertain`, or `check`) and a note on how it was read. When both year exist, the start is not later than the end.
2. A find is classified by its latest possible date against its own site's conquest year: pre-conquest, post-conquest, post-Roman, or undated. Because this class is derived, it must be recalculated when the years or the conquest year change. TODO: decide whether a range ending on the conquest year counts as pre-conquest or post-conquest, and apply that rule in every dataset.
3. A find with no usable date is `undated` and is never counted as pre- or post-conquest.
4. `spans_conquest` is true only for a post-conquest find whose date range could also start before the conquest. `dated_by_context` is true when the date came from other finds in the context, not from the object itself.
5. Every non-blank date expression has a row in the dataset's date mapping, and an export with an unmapped date is not allowed.

### Data Quality

1. Source data is never edited silently. Repairs and discrepancies are recorded (`quality_note`) while original values are kept.
2. Raw tables are never altered. Every cleaning step is code that can be run again.
