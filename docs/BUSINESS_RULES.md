# Business rules

The rules the database follows, written in plain language.

## Identity and relationships

1. Every find has a `find_id` that is unique within its dataset (small finds use their SF number, pottery records a running number). In the combined database each row also has a `record_id`, unique within that build. A `find_id` can repeat across datasets.
2. Every find belongs to exactly one site and one dataset. A site can have several datasets (for example Silchester pre-conquest and Silchester Roman Period).
3. Every row in `pottery_fabrics` and `find_attributes` belongs to exactly one find that exists. A find has at most one row per fabric and at most one value per attribute.
4. Only pottery records have rows in `pottery_fabrics`. Zero counts are not stored.
5. Rows that are not finds (totals, headings, notes, empty lines) are never loaded as finds. Totals are kept for checking.

## Quantity

6. `quantity` always comes with a `quantity_unit` (object, catalogue record, or sherds). Quantities are only added within one unit, and never across datasets that count different things.
7. For a pottery record, the fabric counts should add up to `quantity`. When they do not, the difference is recorded (`counts_match_total`, `quality_note`) and never corrected.

## Original text and standardised values

8. The original text is kept. Dates, categories, materials, units, and quantities each keep an "as written" copy, which is never changed or lost.
9. Fields that only some datasets have are stored in `find_attributes`.

## Dating

10. A date term is read into a `start_year` and `end_year` (BC negative, blank when open), with a certainty (`certain`, `uncertain`, or `check`) and a note on how it was read. When both exist, the start is not later than the end.
11. A find is classified by its **latest possible date** against its own site's conquest year: pre-conquest, post-conquest, post-Roman, or undated. The class is derived, so it must be recalculated when the years or the conquest year change. TODO: decide whether a range ending exactly on the conquest year counts as pre-conquest or post-conquest, and use that rule in every dataset.
12. A find with no usable date is `undated` and is never counted as pre- or post-conquest.
13. `spans_conquest` is true only for a post-conquest find whose range could also start before the conquest. `dated_by_context` is true when the date came from other finds in the context, not from the object.
14. Every non-blank date term has a row in the dataset's date mapping. An export with an unmapped date is not allowed.

## Data quality

15. Source data is never edited silently. Repairs and discrepancies are recorded (`quality_note`) and the original values are kept.
16. Raw tables are never altered. Every cleaning step is code that can be run again.
