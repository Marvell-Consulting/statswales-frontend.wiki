Datasets consist of a set of statistics and their associated metadata. The dataset is built in SW3 as a data cube from a data table and reference, or lookup, data.

## Data tables

For new datasets you need to have a data table. The table should be in CSV format and contain columns for:
* data values (including rows for any calculated totals or averages you want to include)
* all relevant dimensions and [reference codes](#reference-data-lookup-tables-and-date-formatting)
* [measure or data types](#measure-or-data-types)
* [standardised shorthand](#notes) note codes to label specific data values (if required)

In this guidance, we’ll be using the example scenario of data for council tax bands. Here are example rows of a data table for this scenario:

| AreaCode | YearCode | BandCode | NoteCodes | Measure or data type | Data |
| :- | :- | :- | :- | :- | :- |
| 512 | 199697 | A- | | 1 | 256.88 |
| 512 | 199697 | A | x | | |
| 512 | 199697 | B | | 1 | 359.64 |
| 512 | 199697 | C | e | 1 | 411.01 |
| 512 | 199697 | D | | 1 | 462.39 |

### CSV format
The CSV file should have:
* values separated by commas
* headings in the first row
* " " used for quote marks, if needed
* columns in any order
* data values as numeric values only

### Headings
Column headings should have meaningful names, so that you know what each column contains. This will be important when [uploading your CSV](creating-a-new-dataset-in-SW3) into SW3. They can have spaces between words if required.

### Totals
You should include rows in your data table for any totals you want included with the dataset. 

**How to do this**:

### Lookup tables
When you build your cube in SW3, you’ll need to use a lookup table for each dimension in your data table. In our example table, this would mean lookup tables for ‘AreaCode’, ‘YearCode’ and ‘BandCode’. You do not need to add lookup tables for [footnote codes](#footnotes).

SW3 contains common lookup tables for the following types of dimension:
* Geography
* Time series
* Sex and gender
* Ethnicity

Using these common, standardised lookup tables ensures better consistency across StatsWales and improved usability for data consumers. It is strongly recommended you use these lookup tables for these dimensions. You can [access the lookup tables](#) at any time.
 
You must use the reference codes that appear in these lookup tables in your data table. This will ensure that the system can build your cube quickly and with less chance of errors.

In our example, there is no common lookup table available for ‘BandCode’, as this refers to domain specific codes related to council tax bands. In these scenarios, you should prepare your own lookup tables, which you will upload to SW3. 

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

You should only use footnotes when absolutely necessary and when you need to label a specific data measure. For other cases, you have the following options:

| Scenario | What to do |
| :- | :- |
| Note is relevant to all data measures for a specific reference in a dimension, for example all the data measures for a specific year | <ul><li>If using a common lookup table, [create a row notes csv file](#)</li><li>If uploading your own lookup table, add notes to the English and Welsh notes columns</li></ul> |
| Note is relevant to an entire dimension | [Add note to the dimension in SW3](#) |
| Note is relevant to all data measures in a table | [Add note to ‘Statistical quality’ metadata section](#) |
