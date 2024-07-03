# Data preparation
## Data tables

For new datasets you need to have, at minimum, a data or fact table. The table should be in csv format and contain:
* data measures
* references to all relevant dimensions
* standard footnote shortcodes to label specific data measures, as required

Example data table for council tax bands:

| AreaCode | YearCode | BandCode | FootnoteCodes | Data |
| :- | :- | :- | :- | :- |
| 512 | 199697 | A | | 256.88 |
| 512 | 199697 | A- | x | |
| 512 | 199697 | B | | 359.64 |
| 512 | 199697 | C | e | 411.01 |
| 512 | 199697 | D | | 462.39 |

## Totals
You should include rows in your data table for any totals you want included with the dataset. 

**How to do this**:

## Lookup tables
When you build your cube in SW3, you’ll need to use a lookup table for each dimension in your data table. In our example table, this would mean lookup tables for ‘AreaCode’, ‘YearCode’ and ‘BandCode’. You do not need to add lookup tables for [footnote codes].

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