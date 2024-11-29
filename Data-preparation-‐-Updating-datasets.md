## Updating data values

### Lookup tables
When you build your dataset in SW3, you’ll need to select reference data for each dimension in your data table. In our example table, this would mean selecting lookup tables for ‘AreaCode’ and ‘BandCode’, and confirming date formats for 'YearCode'. You do not need to add lookup tables for [data value notes](#notes).

Your lookup table should be in csv format and contain columns for:
* unique identifiers, also known as reference codes
* descriptions in English and Welsh
* sort orders in English and Welsh (if relevant)
* hierarchies (if relevant)
* notes in English and Welsh (if required)

Example lookup table for tax band code:

| BandCode | DescriptionEn | DescriptionCy | SortOrder | NotesEn | NotesCy |
| :- | :- | :- | :- | :- | :- |
| A- | A- | A- | 1 | | |
| A | A | A | 2 | Example note about band A | Nodyn enghreifftiol am y band A |
| B | B | B | 3 | | |
| C | C | C | C | | |
| D | D | D | D | | |

## Reference data (lookup tables and date formatting)
### Footnotes
In SW3 we use standardised footnote shortcodes, following [public sector standards](https://analysisfunction.civilservice.gov.uk/policy-store/symbols-in-tables-definitions-and-help/). These are as follows:

| Shortcode | Meaning | Use |
| :- | :- | :- |
| c | Confidential information | For example, if you could identify details about a single respondent from the data |
| e | Estimated | When a data point is an estimated value |
| f | Forecast | When a data point is a calculated future value instead of an observed value |
| k | Low figure | A low figure that appears as a zero when rounded |
| p | Provisional | When data points are yet to be finalised, or are expected to be revised |
| r | Revised | When a data point has been revised since it was first published |
| u | Low reliability | When data points are of low statistical quality |
| x | Missing data | For example, where data is not collected in a region |
| z | Not applicable | For example, in tables of employment where people under 16 cannot legally be employed |

If you need to provide extra, non-standard information clarifying any of these footnote codes, this should be provided in free text in the [‘Statistical quality’ metadata section](#).