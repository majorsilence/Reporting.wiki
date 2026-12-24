# Expressions and Formulas

An expression is a formula that starts with `=`. You can use one almost anywhere a report property takes a value: the text in a cell,
a colour, whether an item is hidden, a sort order, a group or a filter. Text without the `=` is shown as it is.

Expressions look like VB.NET, but only the functions and operators on this page work, plus any [code of your own](#your-own-code).
Everything here works in both 26.x and 27.x unless it's marked **27.x**.

Looking for something to copy? [Expression Examples](Expression-Examples) has about 40 longer ones for invoices, overdue accounts, totals, dates
and table layout.

* [Quick examples](#quick-examples)
* [Fields, parameters and globals](#fields-parameters-and-globals)
* [Operators](#operators)
* [Conditions](#conditions)
* [Empty values](#empty-values)
* [Text](#text)
* [Formatting](#formatting)
* [Numbers](#numbers)
* [Dates and times](#dates-and-times)
* [Totals and other aggregates](#totals-and-other-aggregates)
* [Look up values in another dataset (27.x)](#look-up-values-in-another-dataset-27x)
* [Your own code](#your-own-code)
* [When an expression doesn't work](#when-an-expression-doesnt-work)

The results on this page are for an order with these values, shown with US English formatting:

| Field | Value |
|-------|-------|
| `OrderId` | 1001 |
| `CustomerName` | Jane Smith |
| `Region` | East |
| `Quantity` | 3 |
| `Amount` | 1234.567 |
| `Rate` | 0.4234 |
| `OrderDate` | January 15, 2024, 2:05 PM |
| `ShippedDate` | February 20, 2024 |
| `Notes` | *(empty)* |

## Quick examples

| To do this | Write this |
|------------|------------|
| Join text and fields | `="Order #" & {OrderId} & " for " & {CustomerName}` |
| Show money | `=Format({Amount}, "C2")` |
| Show a date your way | `=Format({OrderDate}, "MMMM d, yyyy")` |
| Show different text by value | `=IIf({Quantity} > 0, "In stock", "Out of stock")` |
| Replace an empty value | `=IIf(IsNothing({ShippedDate}), "Not shipped", Format({ShippedDate}, "yyyy-MM-dd"))` |
| Add up a column | `=Sum({Amount})` |
| Number the pages, in a page header or footer | `="Page " & {@PageNumber} & " of " & {@TotalPages}` |
| Shade every second table row | `=IIf(RowNumber() Mod 2 = 0, "WhiteSmoke", "White")` in **BackgroundColor** |

## Fields, parameters and globals

There's a short way and a long way to write each one. They mean the same thing, and you can mix them.

| Short | Long | What it is |
|-------|------|------------|
| `{Amount}` | `Fields!Amount.Value` | A field of the dataset |
| `{?Title}` | `Parameters!Title.Value` | A [report parameter](Report-Parameters) |
| `{@PageNumber}` | `Globals!PageNumber` | A value about the report |
| `{!UserID}` | `User!UserID` | A value about the user |

| Global or user value | What it gives |
|----------------------|---------------|
| `{@PageNumber}`, `{@TotalPages}` | Current page and page count. Use them in a page header or footer. |
| `{@OverallPageNumber}`, `{@OverallTotalPages}` | **27.x** The same, ignoring any page number reset |
| `{@ReportName}`, `{@ReportFolder}` | The report's name and folder |
| `{@ExecutionTime}` | When the report started running |
| `Globals!RenderFormat.Name` | The format being exported to |
| `{!UserID}`, `{!Language}` | The user and the language, such as `en-US` |

A parameter that allows several values is a list, so join it to show it:

| Expression | Result |
|------------|--------|
| `=Join({?Regions}, ", ")` | East, West |
| `=Parameters!Regions.Value(0)` | East |
| `=Parameters!Regions.Count` | 2 |
| `=Parameters!Title.Label` | The label the user picked, not the value |

## Operators

| Operators | What they do |
|-----------|--------------|
| `+` `-` `*` `/` | Arithmetic |
| `\` `Mod` `^` | Whole-number division, remainder, power |
| `&` | Join text |
| `=` `<>` `<` `<=` `>` `>=` | Compare. Text comparisons are case-sensitive. |
| `Like` | Match a pattern: `*` is any text and `?` is one character |
| `And` `Or` `Not` | Combine conditions. `AndAlso` and `OrElse` also work and mean the same. |

| Expression | Result |
|------------|--------|
| `=5 + 3 * 2` | 11 |
| `=7 \ 2` | 3 |
| `=7 Mod 2` | 1 |
| `={Region} = "EAST"` | False |
| `=UCase({Region}) = "EAST"` | True |
| `={CustomerName} Like "*Smith*"` | True |
| `={Quantity} > 0 And {Region} = "East"` | True |

Two things differ from VB.NET, so add brackets when you use them:

* `And` and `Or` are worked out from left to right. Write `a Or (b And c)`, not `a Or b And c`.
* A minus sign is applied before `^`, so `-2 ^ 2` is 4.

## Conditions

| Function | Use it to |
|----------|-----------|
| `IIf(condition, a, b)` | Choose between two values. `If(...)` is the same. |
| `Switch(condition, value, condition, value, ...)` | Use the first condition that is true. End with `True, value` for everything else. |
| `Choose(number, a, b, c, ...)` | Pick by position, starting at 1 |

| Expression | Result |
|------------|--------|
| `=IIf({Quantity} > 100, "Large", "Small")` | Small |
| `=Switch({Quantity} >= 5, "High", {Quantity} >= 1, "Low", True, "None")` | Low |
| `=Choose({Quantity}, "one", "two", "three")` | three |

**The first value sets the type of the result.** If the first value is a whole number, the others are rounded to whole numbers too.
Write `0.0` instead of `0` to keep the decimals:

| Expression | Result |
|------------|--------|
| `=IIf({Quantity} = 0, 0, {Amount} / {Quantity})` | 412 |
| `=IIf({Quantity} = 0, 0.0, {Amount} / {Quantity})` | 411.52233333333334 |

Only the value that's chosen is worked out, so a check like this safely avoids dividing by zero.

## Empty values

| Expression | Result |
|------------|--------|
| `=IsNothing({Notes})` | True |
| `=IIf(IsNothing({Notes}), "none", {Notes})` | none |
| `=IIf(Len({Notes}) = 0, "none", {Notes})` | none |
| `=IIf(IsNothing({ShippedDate}), 0, DateDiff("d", {OrderDate}, {ShippedDate}))` | 36 |

`IsNothing` is true when the database has no value (null), but not for text that is blank. `Len(...) = 0` catches both.
Check a date before you use it in `DateDiff` or `DateAdd`, because an empty date causes an error.

## Text

| Expression | Result |
|------------|--------|
| `=Left({CustomerName}, 4)` | Jane |
| `=Right({CustomerName}, 5)` | Smith |
| `=Mid({CustomerName}, 6, 3)` | Smi |
| `=Len({CustomerName})` | 10 |
| `=UCase({Region})` | EAST |
| `=LCase({Region})` | east |
| `=StrConv("jane SMITH", 3)` | Jane Smith |
| `=Trim("  East  ")` | East |
| `=Replace("555-123-4567", "-", "")` | 5551234567 |
| `=InStr({CustomerName}, "Smith")` | 6 |
| `=SplitPart("a-b-c", "-", 2)` | b |
| `=Picture("5551234567", "(xxx) xxx-xxxx")` | (555) 123-4567 |
| `=ToWords(1234.5)` | one thousand two hundred thirty-four and 50 / 100 |
| `=String.Format("{0} units", {Quantity})` | 3 units |

* Positions start at 1.
* Put text in double or single quotes. To include a double quote, write it twice: `"12"" pipe"`.
* For a line break, use `Environment.NewLine`: `={CustomerName} & Environment.NewLine & {Region}`. Plain `vbCrLf` prints the word "vbCrLf".
* Also available: `LTrim`, `RTrim`, `InStrRev`, `StrReverse`, `StrComp`, `StrDup`, `Space`, `Chr`, `Asc`, `Hex`, `Oct`.

## Formatting

`Format(value, "format")` turns a number or date into text, using
[standard](https://learn.microsoft.com/dotnet/standard/base-types/standard-numeric-format-strings) or
[custom](https://learn.microsoft.com/dotnet/standard/base-types/custom-numeric-format-strings) .NET formats.

| Expression | Result |
|------------|--------|
| `=Format({Amount}, "C2")` | $1,234.57 |
| `=Format({Amount}, "#,##0.00")` | 1,234.57 |
| `=Format(-20.5, "#,##0.00;(#,##0.00)")` | (20.50) |
| `=Format({Rate}, "P1")` | 42.3% |
| `=Format({Quantity}, "000")` | 003 |
| `=FormatCurrency({Amount}, 0)` | $1,235 |
| `=Format({OrderDate}, "yyyy-MM-dd")` | 2024-01-15 |
| `=Format({OrderDate}, "dddd, h:mm tt")` | Monday, 2:05 PM |
| `=FormatDateTime({OrderDate}, DateFormat.ShortDate)` | 1/15/2024 |
| `=FormatDateTime({OrderDate}, DateFormat.LongDate)` | Monday, January 15, 2024 |

If a cell holds only a number or a date, you can put the format in the textbox's **Format** property instead.

## Numbers

| Expression | Result |
|------------|--------|
| `=Round({Amount}, 2)` | 1234.57 |
| `=RoundUp(1.21, 1)` | 1.3 |
| `=Ceiling({Amount})` | 1235 |
| `=Floor({Amount})` | 1234 |
| `=Floor({Amount}, 50)` | 1200 |
| `=Fix(-20.5)` | -20 |
| `=Int(-20.5)` | -21 |
| `=Abs(-20.5)` | 20.5 |
| `=Math.Max({Quantity}, 5)` | 5 |
| `=Math.Sqrt(16)` | 4 |
| `=IsNumeric("12")` | True |

* `Round` rounds a half to the nearest even number, so `Round(2.5)` is 2 and `Round(3.5)` is 4.
* `Math.` gives you the .NET [Math](https://learn.microsoft.com/dotnet/api/system.math) functions. Write it with a capital M. The numbers must be
  of the same type, so convert a decimal field first: `=Math.Max(CDbl({Amount}), 100.0)`.
* `Financial.` has `Pmt`, `IPmt`, `PV`, `FV`, `Rate`, `NPer`, `SLN`, `SYD` and `DDB`, for example `=Financial.SLN(1000, 100, 5)`.

To change a value's type, use `CInt`, `CLng`, `CDbl`, `CDec`, `CStr`, `CBool` or `CDate`, for example `=CInt("12") + 1`.

## Dates and times

| Expression | Result |
|------------|--------|
| `=Year({OrderDate})` | 2024 |
| `=MonthName(Month({OrderDate}))` | January |
| `=WeekdayName(Weekday({OrderDate}))` | Monday |
| `=DatePart("q", {OrderDate})` | 1 |
| `=DateDiff("d", {OrderDate}, {ShippedDate})` | 36 |
| `=Format(DateAdd("m", 1, {OrderDate}), "yyyy-MM-dd")` | 2024-02-15 |
| `=Format(DateSerial(Year({OrderDate}), Month({OrderDate}), 1), "yyyy-MM-dd")` | 2024-01-01 |
| `=Format(CDate("2024-02-01"), "dddd")` | Thursday |

`Now()` is the current date and time, and `Today()` is the current date. `Day`, `Hour`, `Minute` and `Second` also work.
If a date arrives as text, as it can from JSON or CSV, convert it first: `=Hour(CDate({OrderDate}))`.

`DateAdd`, `DateDiff` and `DatePart` take one of these codes:

| Code | Means | Code | Means |
|------|-------|------|-------|
| `"yyyy"` | year | `"ww"` | week |
| `"q"` | quarter | `"h"` | hour |
| `"m"` | month | `"n"` | minute |
| `"d"` | day | `"s"` | second |

In a filter or a dataset parameter, "the last seven days" starts at `=DateAdd("d", -7, Today())`.

**27.x** also accepts:

* `Today.AddDays(-7)`, `DateTime.Now.Year` and similar. These work on `Now` and `Today`, not on fields.
* a first day of the week: `=Weekday({OrderDate}, FirstDayOfWeek.Monday)`

## Totals and other aggregates

Use these in a table header or footer, a group header or footer, or anywhere else you need one value for many rows.

| Function | What it gives |
|----------|---------------|
| `Sum`, `Avg`, `Min`, `Max` | Total, average, lowest, highest |
| `Count` | Number of rows where the value isn't null |
| `CountRows` | Number of rows |
| `CountDistinct` | Number of different values |
| `First`, `Last` | Value from the first or last row |
| `Previous`, `Next` | Value from the row before or after this one |
| `RunningValue` | A running total, average, count and so on |
| `RowNumber` | The row's number |
| `StDev`, `StDevP`, `Var`, `VarP` | Standard deviation and variance |

You can aggregate a calculation, not only a field:

```vb
=Sum({Amount} * {Quantity})
=Sum(IIf({Region} = "East", {Amount}, 0.0))
={Region} & " (" & CountRows() & " orders)"
```

### Which rows are counted

Without a scope, an aggregate covers the rows where it sits: the group in a group header or footer, or the whole table in the table's
header or footer. To use different rows, name them in quotes as the last argument.

| Expression | Rows | Works in |
|------------|------|----------|
| `=Sum({Amount})` | The current group or table | 26.x and 27.x |
| `=Sum({Amount}, "Orders")` | The whole `Orders` dataset | 26.x and 27.x |
| `=Sum({Amount}, "ByRegion")` | The `ByRegion` group | **27.x** |
| `=CountRows("ByRegion")` | The `ByRegion` group | 26.x and 27.x |
| `=RowNumber("ByRegion")` | Starts again at 1 in each `ByRegion` group | 26.x and 27.x |
| `=RunningValue({Amount}, Sum, "ByRegion")` | Starts again in each `ByRegion` group | 26.x and 27.x |
| `=RunningValue({Amount}, Sum)` | Runs through the whole table | 26.x and 27.x |

* On 26.x, get a group's total by putting `=Sum({Amount})` in that group's header or footer.
* A group's share of the total, in its header or footer: `=Sum({Amount}) / Sum({Amount}, "Orders")`.
* Outside a table, list, matrix or chart, always name the dataset: `=Sum({Amount}, "Orders")` or `=First({CustomerName}, "Orders")`.
* You can't put one aggregate inside another.

See [Grouping, Sorting, and Aggregates](Grouping-and-Aggregates) for how to set up groups.

## Look up values in another dataset (27.x)

These find rows in a second dataset, like a join. Here `Regions` is a dataset with the fields `Name` and `Manager`:

| Expression | What it gives |
|------------|---------------|
| `=Lookup({Region}, {Name}, {Manager}, "Regions")` | The manager from the first row where `Name` matches this order's `Region` |
| `=Join(LookupSet({Region}, {Name}, {Manager}, "Regions"), ", ")` | The managers from every matching row |
| `=Join(MultiLookup({?Regions}, {Name}, {Manager}, "Regions"), ", ")` | One manager for each value in a list |

The first argument comes from the current row, and the second and third come from the other dataset.
On 26.x, join the tables in the dataset's query instead.

27.x also has `InScope("ByRegion")`, which is true inside that group.

## Your own code

A report can carry its own VB.NET functions, which you call with `Code.`, for example `=Code.Twice({Quantity})`.

On .NET 8 and later the report engine can't compile that code by itself, so your application has to supply a compiler, or the report fails to load.
In 27.x, the `Majorsilence.Reporting.RoslynCode` package does this.
If you only need a calculation, it's simpler to do it in the dataset's query or in your application.

## When an expression doesn't work

| What you see | Likely cause |
|--------------|--------------|
| "Function ... is not known" | The function isn't supported. `Split`, `FormatNumber`, `FormatPercent`, `Sign` and `Coalesce` aren't. Use `SplitPart`, `Format`, `Math.Sign` and `IIf(IsNothing(...))`. It can also mean the values are the wrong type, such as a date that arrived as text. |
| "Unterminated string!" | There's a comment in the expression. `'` starts text here, not a comment. |
| "Scope ... does not reference a known DataSet" | The name in quotes is misspelled, or it's a group name on 26.x |
| "Field ... not found" | The name is misspelled, or the item is outside a table and needs `First({Name}, "DataSet")` |
| "End of expression expected" | A .NET method on a field, such as `{Region}.ToUpper()`. Use `UCase({Region})`. |
| `Majorsilence.Reporting.Rdl.VBFunctions` in the report | `Fields!Quantity.Value.ToString()`. Use `CStr({Quantity})`. |
| The expression's own words in the report | The `=` at the start is missing, or a name isn't recognized, such as `=Region` instead of `={Region}` |
| `∞` or `NaN` | Dividing by zero. Check the divisor with `IIf` first. |
| Decimals are missing | The first value in `IIf` or `Switch` is a whole number. Write `0.0` instead of `0`. |

See also [Conditional Formatting](Conditional-Formatting) and [Page Headers, Footers, and Page Numbers](Page-Headers-and-Footers).
