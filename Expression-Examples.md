# Expression Examples

Ready-made expressions for common jobs. Copy one, then change the field, parameter and dataset names to match your report.
For how expressions work and the full list of functions, see [Expressions and Formulas](Formulas).

Everything here works in both 26.x and 27.x. An expression can run over several lines, as the longer ones here do.

* [Names and addresses](#names-and-addresses)
* [Invoices and money](#invoices-and-money)
* [Due dates and overdue accounts](#due-dates-and-overdue-accounts)
* [Totals, shares and comparisons](#totals-shares-and-comparisons)
* [Dates](#dates)
* [Titles, headers and footers](#titles-headers-and-footers)
* [Table layout and colours](#table-layout-and-colours)

The results come from these three invoices in a dataset called `Invoices`, grouped by `Region` in a group called `ByRegion`.
They use US English formatting, and `{?AsOf}` is May 1, 2024.

| Field | Invoice 1 | Invoice 2 | Invoice 3 |
|-------|-----------|-----------|-----------|
| `InvoiceId` | 1001 | 1002 | 1003 |
| `FirstName`, `MiddleName`, `LastName` | Jane, *(empty)*, Smith | Omar, B., Khan | Ana, *(empty)*, Cruz |
| `Address1` | 12 Water Street | 5 Duke Street | 900 Main Street |
| `Address2` | *(empty)* | Suite 200 | *(empty)* |
| `City`, `Province`, `PostalCode` | St. John's, NL, A1C 1A1 | Halifax, NS, B3J 1N9 | Winnipeg, MB, R3C 1A5 |
| `Phone` | 7095551234 | *(empty)* | 2045550199 |
| `Region` | East | East | West |
| `InvoiceDate` | Jan 15, 2024 | Mar 31, 2024 | Dec 1, 2024 |
| `DueDate` | Feb 14, 2024 | Apr 30, 2024 | Dec 31, 2024 |
| `Quantity`, `Price` | 3, 19.99 | 1, 100.00 | 10, 4.50 |
| `Discount`, `TaxRate` | 0.10, 0.15 | 0.00, 0.15 | 0.25, 0.12 |
| `Amount`, `PaidAmount` | 1250.00, 250.00 | 480.00, 480.00 | -75.50, 0.00 |
| `LastYear` | 1000.00 | 600.00 | 0.00 |
| `InStock`, `ReorderAt` | 4, 10 | 0, 5 | 60, 20 |
| `BirthDate` | Jun 15, 1980 | May 1, 1990 | Dec 31, 2001 |

## Names and addresses

**Full name, with a middle name only when there is one**

```vb
={FirstName} & IIf(Len({MiddleName}) = 0, "", " " & {MiddleName}) & " " & {LastName}
```

Gives: `Jane Smith` · `Omar B. Khan` · `Ana Cruz`

**Last name first, with a middle initial**

```vb
={LastName} & ", " & {FirstName}
  & IIf(Len({MiddleName}) = 0, "", " " & Left({MiddleName}, 1) & ".")
```

Gives: `Smith, Jane` · `Khan, Omar B.` · `Cruz, Ana`

**Mailing address, without a blank line when there is no second address line**

```vb
={FirstName} & " " & {LastName} & Environment.NewLine
  & {Address1} & Environment.NewLine
  & IIf(Len({Address2}) = 0, "", {Address2} & Environment.NewLine)
  & {City} & ", " & {Province} & "  " & {PostalCode}
```

Gives, for invoices 1 and 2:

```text
Jane Smith
12 Water Street
St. John's, NL  A1C 1A1

Omar Khan
5 Duke Street
Suite 200
Halifax, NS  B3J 1N9
```

Turn on **CanGrow** for the textbox so every line shows.

**Phone number**

```vb
=IIf(Len({Phone}) = 10, Picture({Phone}, "(xxx) xxx-xxxx"), "No phone")
```

Gives: `(709) 555-1234` · `No phone` · `(204) 555-0199`

## Invoices and money

**Invoice number with the year and leading zeros**

```vb
="INV-" & Year({InvoiceDate}) & "-" & Format({InvoiceId}, "000000")
```

Gives: `INV-2024-001001` · `INV-2024-001002` · `INV-2024-001003`

**Line total after a discount**

```vb
=Format({Quantity} * {Price} * (1 - {Discount}), "C2")
```

Gives: `$53.97` · `$100.00` · `$33.75`

**Line total with tax, rounding each part to cents**

```vb
=Format(Round({Quantity} * {Price} * (1 - {Discount}), 2)
  + Round({Quantity} * {Price} * (1 - {Discount}) * {TaxRate}, 2), "C2")
```

Gives: `$62.07` · `$115.00` · `$37.80`

**Total of every line, in a table footer**

```vb
=Format(Sum({Quantity} * {Price} * (1 - {Discount})), "C2")
```

Gives: `$187.72`

**Negative amounts in brackets, and a dash for zero**

```vb
=Format({Amount}, "$#,##0.00;($#,##0.00);-")
```

Gives: `$1,250.00` · `$480.00` · `($75.50)`

**Show the discount only when there is one**

```vb
=IIf({Discount} > 0, Format({Discount}, "P0") & " off", "")
```

Gives: `10% off` · *(nothing)* · `25% off`

**Amount in words, for a cheque**

```vb
=UCase(Left(ToWords({Amount}), 1)) & Mid(ToWords({Amount}), 2) & " dollars"
```

Gives: `One thousand two hundred fifty and 00 / 100 dollars` · `Four hundred eighty and 00 / 100 dollars` · `Negative seventy-five and 50 / 100 dollars`

## Due dates and overdue accounts

`{?AsOf}` is a date parameter. Use `Today()` in its place to always compare with the current date.

**Payment status**

```vb
=Switch(
  {PaidAmount} >= {Amount}, "Paid",
  {DueDate} < {?AsOf}, "Overdue by " & DateDiff("d", {DueDate}, {?AsOf}) & " days",
  DateDiff("d", {?AsOf}, {DueDate}) <= 7, "Due this week",
  True, "Due " & Format({DueDate}, "MMM d, yyyy"))
```

Gives: `Overdue by 77 days` · `Paid` · `Paid`

**A colour to match**, in the textbox's **Color** property

```vb
=Switch(
  {PaidAmount} >= {Amount}, "Green",
  {DueDate} < {?AsOf}, "Red",
  True, "Black")
```

Gives: `Red` · `Green` · `Green`

**Aging group. Use it as a cell value or as a group expression**

```vb
=Switch(
  DateDiff("d", {DueDate}, {?AsOf}) <= 0, "Current",
  DateDiff("d", {DueDate}, {?AsOf}) <= 30, "1-30 days",
  DateDiff("d", {DueDate}, {?AsOf}) <= 60, "31-60 days",
  DateDiff("d", {DueDate}, {?AsOf}) <= 90, "61-90 days",
  True, "Over 90 days")
```

Gives: `61-90 days` · `1-30 days` · `Current`

**Total owing for one aging column, in a table footer**

```vb
=Format(Sum(IIf(
  DateDiff("d", {DueDate}, {?AsOf}) > 60 And DateDiff("d", {DueDate}, {?AsOf}) <= 90,
  {Amount} - {PaidAmount},
  0.0)), "C2")
```

Gives: `$1,000.00`

Here the results are for all three invoices.

## Totals, shares and comparisons

**Group heading with a count and a total**

```vb
={Region} & ": " & CountRows()
  & IIf(CountRows() = 1, " invoice, ", " invoices, ")
  & Format(Sum({Amount}), "C2")
```

Gives: `East: 2 invoices, $1,730.00` · `West: 1 invoice, -$75.50`

The second result is for the West group.

**Each row's share of the whole dataset**

```vb
=Format({Amount} / Sum({Amount}, "Invoices"), "P1")
```

Gives: `75.6%` · `29.0%` · `-4.6%`

**Change from last year**

```vb
=IIf({LastYear} = 0, "n/a",
  Format(({Amount} - {LastYear}) / {LastYear}, "+0.0%;-0.0%;0.0%"))
```

Gives: `+25.0%` · `-20.0%` · `n/a`

**Running balance**

```vb
=RunningValue({Amount} - {PaidAmount}, Sum)
```

Gives: `1000` · `1000` · `924.5`

Add the group's name as a third argument to start again in each group.

**Count the rows that match a condition**

```vb
=Sum(IIf({PaidAmount} >= {Amount}, 1, 0)) & " of " & CountRows() & " paid"
```

Gives: `2 of 3 paid`

**Average price, weighted by quantity**

```vb
=Format(Sum({Quantity} * {Price}) / Sum({Quantity}), "C2")
```

Gives: `$14.64`

**Average that leaves out zero and negative amounts**

```vb
=Format(IIf(Sum(IIf({Amount} > 0, 1, 0)) = 0, 0.0,
  Sum(IIf({Amount} > 0, {Amount}, 0.0)) / Sum(IIf({Amount} > 0, 1, 0))), "C2")
```

Gives: `$865.00`

## Dates

**First day of the month**

```vb
=Format(DateSerial(Year({InvoiceDate}), Month({InvoiceDate}), 1), "MMM d, yyyy")
```

Gives: `Jan 1, 2024` · `Mar 1, 2024` · `Dec 1, 2024`

**Last day of the month**

```vb
=Format(DateAdd("d", -1,
  DateAdd("m", 1, DateSerial(Year({InvoiceDate}), Month({InvoiceDate}), 1))), "MMM d, yyyy")
```

Gives: `Jan 31, 2024` · `Mar 31, 2024` · `Dec 31, 2024`

**First day of the week, starting on Sunday**

```vb
=Format(DateAdd("d", 1 - Weekday({InvoiceDate}), {InvoiceDate}), "MMM d, yyyy")
```

Gives: `Jan 14, 2024` · `Mar 31, 2024` · `Dec 1, 2024`

**Quarter**

```vb
=Year({InvoiceDate}) & " Q" & DatePart("q", {InvoiceDate})
```

Gives: `2024 Q1` · `2024 Q1` · `2024 Q4`

**Fiscal year that starts in April, named after the year it ends in**

```vb
="FY " & IIf(Month({InvoiceDate}) >= 4, Year({InvoiceDate}) + 1, Year({InvoiceDate}))
```

Gives: `FY 2024` · `FY 2024` · `FY 2025`

**Month to group or sort by**

```vb
=Format({InvoiceDate}, "yyyy-MM")
```

Gives: `2024-01` · `2024-03` · `2024-12`

**Age in years on a date**

```vb
=DateDiff("yyyy", {BirthDate}, {?AsOf})
  - IIf(Format({BirthDate}, "MMdd") > Format({?AsOf}, "MMdd"), 1, 0)
```

Gives: `43` · `34` · `22`

## Titles, headers and footers

**Date range**

```vb
="Invoices from " & Format({?FromDate}, "MMM d, yyyy")
  & " to " & Format({?AsOf}, "MMM d, yyyy")
```

Gives: `Invoices from Jan 1, 2024 to May 1, 2024`

**Values the user picked**

```vb
="Regions: " & Join({?Regions}, ", ")
```

Gives: `Regions: East, West`

**Parameter that can be left empty**

```vb
=IIf(Len({?Employee}) = 0, "All employees", "Employee: " & {?Employee})
```

Gives: `All employees`

**Note at the bottom of each page, in the page footer**

```vb
=IIf({@PageNumber} < {@TotalPages}, "Continued on the next page", "End of report")
```

Gives: `End of report`

**When it was printed, and by whom**

```vb
="Printed " & Format({@ExecutionTime}, "MMM d, yyyy h:mm tt") & " by " & {!UserID}
```

## Table layout and colours

**Show a group's name only on its first row**

```vb
=IIf(RowNumber("ByRegion") = 1, {Region}, "")
```

Gives: `East` · *(nothing)* · `West`

**Shade every second row, starting again in each group**, in **BackgroundColor**

```vb
=IIf(RowNumber("ByRegion") Mod 2 = 0, "#F2F2F2", "White")
```

Gives: `White` · `#F2F2F2` · `White`

**Stock level**

```vb
=Switch({InStock} = 0, "Out of stock", {InStock} <= {ReorderAt}, "Reorder", True, "OK")
```

Gives: `Reorder` · `Out of stock` · `OK`

**Traffic light colours to match**, in **BackgroundColor**

```vb
=Switch({InStock} = 0, "#F8D7DA", {InStock} <= {ReorderAt}, "#FFF3CD", True, "#D1E7DD")
```

Gives: `#FFF3CD` · `#F8D7DA` · `#D1E7DD`

**Simple bar drawn with text**

```vb
=StrDup(Round({InStock} / 10), "|")
```

Gives: *(nothing)* · *(nothing)* · `||||||`

**Web link, in a textbox's hyperlink action**

```vb
="https://example.com/invoices/" & {InvoiceId}
  & "?name=" & EscapeDataString({FirstName} & " " & {LastName})
```

Gives: `https://example.com/invoices/1001?name=Jane%20Smith` · `https://example.com/invoices/1002?name=Omar%20Khan` · `https://example.com/invoices/1003?name=Ana%20Cruz`
