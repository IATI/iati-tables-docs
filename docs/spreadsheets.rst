.. _spreadsheets: 

****************
Spreadsheets
****************

To work with all IATI data in a spreadsheet program such as Microsoft Excel or Google Sheets, you can use the `CSV Zip Download <https://tables.iatistandard.org/>`_.
You can also prepare and filter IATI data using `IATI Tables Datasette <https://datasette.tables.iatistandard.org/>`_, and download the results in CSV format. 

When working with IATI Tables data in spreadsheet programs, we recommend the following:

Disable Auto-Formatting
========================

When opening CSV files, spreadsheet programs try to automatically assign types to each column, for example for numbers and dates. 
Auto-formatting removes leading zeros from numerical identifiers, for example transforming the identifier :code:`00010` into :code:`10`.

To prevent these incorrect transformations, disable auto-formatting when loading CSV data into spreadsheets. For example, in Google Sheets, take the following steps:

1. Create an empty spreadsheet
2. Select :code:`File > Import`
3. Upload the file you want to import
4. On the :code:`Import file` screen, uncheck the box labelled "Convert text to numbers, dates and formulas"
5. Click :code:`Import data`

Check the Imported Values
=========================

Keep a copy of the original CSV. After importing it, check a few identifier
values against the original file before joining tables. A row count alone
cannot detect identifiers that have changed from :code:`001` to :code:`1`.
If you disabled automatic conversion, also check that any columns you intend
to calculate with are stored as numbers, not just displayed as digits. Convert
only the columns that represent numerical measures, leaving identifiers as
text.

Try this with a small
`example CSV <https://spreadsheettoapp.ai/examples/csv-workbook-identifier-handoff.csv>`_
before importing a full table. This fictional file (not IATI data) has five
identifiers, including :code:`001`, :code:`1`, :code:`010`, :code:`10`
and :code:`9876543210987654`. Import it with the identifier column
stored as text. Check that each identifier is unchanged and still associated
with its original label. The five quantities in column C are in the same
unit. If the headers occupy row 1, :code:`=COUNT(C2:C6)` should return 5 and
:code:`=SUM(C2:C6)` should return 48 once the quantities are numerical values.
A correct total does not by itself establish that the identifiers survived.

For IATI data, take account of the units and currencies before calculating
totals; the example above illustrates an import check, not an IATI aggregation
method.
