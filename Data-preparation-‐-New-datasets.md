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

### Totals and averages
You should include rows in your data table for any totals or averages you want to include with the dataset. The rows should contain:
* totals or averages
* correct [references codes](#reference-data-lookup-tables-and-date-formatting) or [date formats](#date-formatting)
* a [standard note code](#notes) indicating whether the data value is a total (t) or an average (a)

In our council tax example, the AreaCode dimension refers to local authorities. If you wanted to include a total for the whole of Wales, you would need to include a row containing the total, the reference code for Wales [596] and a ‘t’ note code. If the value for Wales was an average, this would be an ‘a’ note code.

If your data contains hierarchies with multiple layers - for example economic regions, which are groupings of local authorities - you can provide multiple totals or averages. For example, a total for each economic region and a total for Wales.

## Reference data (lookup tables and date formatting)
When you build your dataset in SW3, you’ll need to select reference data for each dimension in your data table. In our example table, this would mean selecting lookup tables for ‘AreaCode’ and ‘BandCode’, and confirming date formats for 'YearCode'. You do not need to add lookup tables for [data value notes](#notes).

### Standardised reference data
SW3 has standardised, centrally-managed lookup tables for:
* age
* ethnicity
* geography
* religion
* sex and gender

SW3 does not use lookup tables for dimensions containing dates, instead taking a [standardised approach to formatting](#date-formatting).

Using standardised reference data for these data types:
* ensures better consistency across StatsWales
* standardises English and Welsh descriptions
* improves usability for data consumers

You can [access the standardised lookup tables [link TBD]](#) at any time. You **must use** the reference codes that appear in these lookup tables in your data table. This will ensure that the system can build your dataset effectively and with less chance of errors.

#### Geography
SW3 contains standardised lookup tables and hierarchies for:
* Agricultural regions
* Built-up areas
* Economic regions
* Education consortia
* Electoral wards
* ITL (International Territorial Levels) regions
* Fire and rescue authorities
* GP practices
* Hospitals
* National parks
* Local authorities
* Local authorities divided into areas inside and outside national parks
* Local health boards
* Primary care clusters
* Police authorities
* Rail stations
* Schools
* Senedd constituencies
* Senedd electoral regions
* Super output areas (MSOAs and LSOAs)
* UK regions
* Westminster constituencies

Local authorities can be grouped into the following hierarchies:
* Agricultural regions
* City regions
* Economic regions
* Education consortia
* Fire and rescue authorities
* Local health boards
* Police authorities

If your data involves any of these hierarchies, you need to **include values for all hierarchical groupings**. These will be either [totals or averages](#totals-and-averages). For example, the values for each economic region will be a total of all the local authorities in that region.

#### Date formatting
SW3 can only accept certain date formats in your data table. When you [build your dataset](Creating-a-new-dataset-in-SW3) in SW3, for dimensions containing dates [you’ll be asked about the date formats you’ve used](Creating-a-new-dataset-in-SW3#date-formatting).

The dates that will appear on the consumer website, that is the English and Welsh descriptions, are standardised and built into the system.

##### Year formats
| Format in data table | Example | How it will appear on website |
| :- | :- | :- |
| YYYYYYYY | 20222023 | 2022-23 |
| YYYY-YYYY | 2022-2023 | 2022-23 |
| YYYY/YYYY | 2022/2023 | 2022/23 |
| YYYYYY | 202223 | 2022-23 |
| YYYY-YY | 2022-23 | 2022-23 |
| YYYY/YY | 2022/23 | 2022/23 |
| YYYY | 2022 | 2022 |

##### Quarter formats
Any of the year formats followed by a quarter code.

| Quarter format in data table | Example | How it will appear on website |
| :- | :- | :- |
| QX | 2022Q1 | Q1 2022 |
| _QX | 2022_Q1 | Q1 2022 |
| -QX | 2022-Q1 | Q1 2022 |
| X | 20221 | Q1 2022 |
| _X | 2022_1 | Q1 2022 |
| -X | 2022-1 | Q1 2022 |

##### Month formats
Any of the year formats followed by a month code.

| Month format in data table | Example | How it will appear on website |
| :- | :- | :- |
| MMM | 2022Jan | January 2022 |
| mMM | 2022m01 | January 2022 |
| MM | 202201 | January 2022 |

##### Specific dates
| Format in data table | Example | How it will appear on website |
| :- | :- | :- |
| DD/MM/YYYY | 01/01/2022 | 1 January 2022 |
| DD-MM-YYYY | 01-01-2022 | 1 January 2022 |
| YYYY-MM-DD | 2022-01-01 | 1 January 2022 |
| YYYYMMDD | 20220101 | 1 January 2022 |

##### Year type
You also need to know the type of year the dimension covers, either:
* Academic (1 September to 31 August)
* Calendar (1 January to 31 December)
* Financial (1 April to 31 March)
* Tax (6 April to 5 April)

### User-generated reference data
For dimensions not containing any of the [standardised reference data](#standardised-reference-data), you should prepare your own lookup tables, which you will upload to SW3. In our example, this would be the case for the ‘BandCode’ dimension, which uses domain-specific reference codes for council tax bands.

Your lookup table should be in [csv format](#csv-format) and contain the following columns:
| Heading | What the column contains |
| :- | :- |
| RefCode | Reference codes |
| Description_en | Description (English) |
| Description_cy | Description (Welsh) |
| SortOrder | Sort order (if needed) |
| Hierarchy | Hierarchy |

Example part of lookup table for tax band code:
| RefCode | Description_en | Description_cy | SortOrder |
| :- | :- | :- | :- |
| A- | A- | A- | 1 |
| A | A | A | 2 |
| B | B | B | 3 |
| C | C | C | 4 |
| D | D | D | 5 |

It is important **these specific column headings** are used. Lookup table notes are not accepted in SW3. Any notes needed should be provided in the most appropriate [metadata section](#metadata).

### Dimension names
When you add reference data in SW3, you’ll also need to add what you want the dimension to be called on the consumer side, for example ‘Local authorities’. It is important that this name is **concise** and **clearly explains** what the dimension contains.

### Measure or data types
A measure or data type indicates what the data value represents. You **must** include a column for this in your data table, even if there is only one type of measure or data value in your dataset. Including the measure or data type helps consumers better understand the data in your dataset.

For a dimension containing measure or data types, you should prepare your own lookup table, which you will upload to SW3. It should be in [csv format](#csv-format) and contain the following columns and contents:

| Heading | What the column contains |
| :- | :- |
| RefCode | Reference codes |
| Measure or data type | Any of the following:<ul><li>Numerical values</li><li>Percentage</li><li>Rank</li><li>Decile</li><li>Quintile</li><li>...</li></ul> |
| Format | Any of the following:<ul><li>Decimal</li><li>Float</li><li>Integer</li><li>Long</li><li>Percentage</li><li>String</li><li>Boolean</li><li>Date</li><li>DateTime</li><li>Time</li><li>Timestamp</li></ul> |
| Description_en | Description in English of what the measure actually represents, <br>such as ‘House price as a percentage of median salary’ |
| Description_cy | Description in Welsh |

Example measure or data type lookup table for our council tax example:
| RefCode | Measure or data type | Format | Description_en | Description_cy |
| :- | :- | :- | :- | :- |
| 1 | Numerical value | Decimal | Council tax in £ | Treth cyngor mewn £ |
| 2 | Percentage | Percentage | % of median monthly salary | % o ganolrif cyflog misol |
| 3 | Rank | Integer | Rank of council tax band | Safle band treth gyngor |

_Please note this example is for demonstration purposes only and is not a genuine lookup table for council tax data._

## Notes
### Data value notes (formerly footnotes and missing data)
You should only add a note to a specific data value when absolutely necessary. SW3 uses shorthand note codes, with standardised explanations, closely following [public sector standards](https://analysisfunction.civilservice.gov.uk/policy-store/symbols-in-tables-definitions-and-help/). These are as follows:

| Shorthand <br>(Not case sensitive) | Meaning | Use |
| :- | :- | :- |
| a | Average | When a data value is an average of other values |
| c | Confidential information | For example, if a data value has been suppressed because you could identify details about specific people from the data.<br>Note that there is no way in SW3 to mask or suppress values, so this must be done in your data table. |
| e | Estimated | When a data value is an estimated value |
| f | Forecast | When a data value is a calculated future value instead of an observed value |
| k | Low figure | A low figure that appears as a zero when rounded |
| p | Provisional | When a data value is yet to be finalised, or is expected to be revised |
| r | Revised | When a data value has been revised since it was first published |
| t | Total | When a data value is a total of other values |
| u | Low reliability | When a data value is of low statistical quality |
| x | Missing data | For example, where a data value is not collected in a region |
| z | Not applicable | For example, in tables of employment where people under 16 cannot legally be employed |

If you need to provide any custom explanations to clarify any note codes used, these should be provided in the most appropriate [metadata section](#metadata).

If you need to add multiple note codes to a single data value, these should be comma separated, for example ‘p,f’.

### Other notes
All other notes about dimensions or the dataset should be provided in the most appropriate [metadata section](#metadata).