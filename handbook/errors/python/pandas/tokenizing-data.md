---
title: pandas found a row with the wrong number of columns
match: 'ParserError: Error tokenizing data'
example: 'pandas.errors.ParserError: Error tokenizing data. C error: Expected 3 fields in line 5, saw 4'
links: https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html
---

## Cause
`read_csv` expects every row to have the same number of columns as the header. A row
with extra commas inside unquoted text, a different separator like `;`, or metadata
lines before the header triggers this error.

## Fix
1. Pass the real separator if the file is not comma-separated:
   `pd.read_csv("data.csv", sep=";")`
2. Skip comment or metadata lines before the header:
   `pd.read_csv("data.csv", skiprows=2)` or `comment="#"`
3. Wrap text values that contain commas in double quotes (`"a, b"`), or fix the broken
   line shown in the message.
4. Only if dropping malformed rows is acceptable, skip them with `on_bad_lines="skip"`
   (or `"warn"` to see which lines were skipped).
