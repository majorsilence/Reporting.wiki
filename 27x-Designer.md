# The report designer (27.x)

> **27.x only (the `main` branch, currently a pre-release).** For the current 26.x packages, see
> [Report Designer Basics](Report-Designer-Basics).

In 27.x the designer has a ribbon, document tabs and a properties panel in place of the old menus,
toolbars and child windows. It runs on Windows, macOS and Linux. Report files don't change, and there is no
switch back to the old layout.

![The report designer](images/27x/designer-light.png)

* [The window](#the-window)
* [The ribbon](#the-ribbon)
* [Where did it go?](#where-did-it-go)
* [Properties](#properties)
* [The design surface](#the-design-surface)
* [Wizard and expression editor](#wizard-and-expression-editor)
* [Themes](#themes)
* [Keyboard shortcuts](#keyboard-shortcuts)
* [Map file designer](#map-file-designer)
* [Embedding the designer](#embedding-the-designer)

## The window

From top to bottom:

* **Document row:** Save, Undo and Redo, a tab for each open report, **+** for a new one, and the light/dark switch.
* **Ribbon:** the commands, on five tabs. **File** at the left opens a menu.
* **Expression row (fx):** the expression of the selected text box.
* **Design surface**, with the properties panel on its right.
* **Status bar:** what is selected, its position and size, the measurement units and the zoom.

## The ribbon

| Tab | What it has |
|---|---|
| **File** | New Report, Open, Close, Close All, Save, Save As, Print, Export, Recent Files, Options, Help, Support, About, Exit |
| **Home** | Clipboard, font and colours, text alignment and padding, the most used items to insert, arranging, find and replace, and the view buttons |
| **Insert** | Text Box, Table, Matrix, List, Chart, Image, Subreport, Rectangle, Line, Grid, and any custom report items such as barcodes |
| **Layout** | Align, size, spacing, padding, centering and the alignment grid |
| **Data** | Data Sources, Data Sets, Create Shared Data Source, Embedded Images, Report Code, Modules and Classes |
| **View** | Design, Source and Preview, Show Report in Browser, Properties Panel, Show Expressions, Select Tool, Zoom, Validate RDL and the desktop server |

When the window is too narrow, the groups that don't fit move into a menu at the right-hand end.

**File > Export** offers PDF, PDF (Old Style), TIF, SVG, CSV, Excel 2007, Excel 2007 (Table Only), Word (DOCX), RTF,
PowerPoint (PPTX), XML, HTML and MHT.

## Where did it go?

| In 26.x | In 27.x |
|---|---|
| **File > New Report** | **File > New Report**, or **+** beside the tabs |
| **Data > Data Sources** | **Data** tab, **Data Sources** |
| **Data > Data Sets > (name)** | **Data** tab, **Data Sets**, then the data set |
| **Report > Report Properties**, **Report > Report Parameters** | Click an empty part of the design surface so nothing is selected, then right-click it and choose **Properties...** The dialog has Report and Parameters pages. |
| **Format** menu | **Layout** tab. Font and text alignment are on **Home**. |
| RDL Text view | **Source** (Shift+F7), or the **RDL Text** tab under the design surface |
| Tools > Options | **File > Options** |
| Window list, Cascade, Tile | The document tabs. Right-click a tab for its menu. |

## Properties

The panel shows the selected item. Press F4 to hide or show it.

* **Common** has the settings people change most, in sections such as Value, Layout, Text, Fill and Border, and Visibility.
* **All** has every property.

The line under the title shows what the item is inside, for example `SalesTable > Detail`. Choose a name in it to
select that instead. Changes made here can be undone like any other.

To use the dialog with all the settings of an item, right-click the item and choose **Properties...**

## The design surface

Text boxes show short placeholders where they used to show the whole expression:

| Expression | Shown as |
|---|---|
| `=Fields!Revenue.Value` | `[Revenue]` |
| `=Sum(Fields!Revenue.Value)` | `[Sum(Revenue)]` |
| `=Parameters!Year.Value` | `[@Year]` |
| `=Globals!PageNumber` | `[&PageNumber]` |
| Anything longer | `«Expr»` |

This changes only what is drawn. The report file keeps the full expression. To see expressions in full, choose
**View > Show Expressions**.

## Wizard and expression editor

The New Report wizard lists its steps on the left, so you can see how far along you are:

![The New Report wizard on the Grouping step](images/27x/wizard.png)

The expression editor checks what you type with the report engine:

![The expression editor](images/27x/expression.png)

## Themes

The switch at the right of the document row changes between light and dark. **File > Options** has the full list:
Modern Light, Modern Dark, Default, Light, Dark, Classic, Aero, and Custom for a CSS file of your own.

![The report designer in Modern Dark](images/27x/designer-dark.png)

The page is white in every theme, so it matches the printed report.

A custom theme uses the CSS subset described in
[Theming with CSS](https://github.com/majorsilence/Majorsilence.Forms/blob/main/docs/theming.md), plus variables for
the designer and viewer that start with `--rdl-`. The easiest start is a copy of
[modern-light.css](https://github.com/majorsilence/Reporting/blob/main/RdlViewer/Themes/modern-light.css) or
[modern-dark.css](https://github.com/majorsilence/Reporting/blob/main/RdlViewer/Themes/modern-dark.css).

## Keyboard shortcuts

| Key | Action |
|---|---|
| Ctrl+N, Ctrl+O, Ctrl+S, Ctrl+P | New report, open, save, print |
| Ctrl+W, Ctrl+Shift+W | Close the report, close all |
| Ctrl+Q | Exit |
| Ctrl+Z, Ctrl+Y | Undo, redo |
| Ctrl+X, Ctrl+C, Ctrl+V, Ctrl+A | Cut, copy, paste, select all |
| Ctrl+F, Ctrl+F3, Ctrl+H, Ctrl+G | Find, find next, replace, go to line (Source view) |
| F7, Shift+F7, F5 | Design, Source, Preview |
| F6 | Show the report in the browser |
| F4 | Properties panel |

## Map file designer

The map file designer has the same ribbon and themes. A list on the left shows every polygon, line and text. Choosing one
selects it on the map, and selecting on the map marks it in the list.

![The map file designer](images/27x/map-light.png)

## Embedding the designer

`RdlUserControl` has the same ribbon and properties panel. See
[Hosting the viewer and designer](27x-Hosting-Controls) for putting it in a WinForms, WPF, Avalonia, Uno or GTK 4 window.

| Member | What it does |
|---|---|
| `ShowFileButton` | Shows the File button and Save. True by default. When false, the control leaves Ctrl+N, Ctrl+O, Ctrl+S and Ctrl+P to your form. |
| `ShowThemeSwitch` | Shows the light/dark switch. False by default. The choice is not saved. |
| `UseTheme(name)` | Gives this control its own theme, for example `"Modern Dark"`. With `"Custom"`, pass the path of a CSS file as well. |
| `UseThemeCss(css)` | The same, from CSS text. |

```csharp
var designer = new Majorsilence.Reporting.RdlDesign.RdlUserControl
{
    Dock = Majorsilence.Forms.DockStyle.Fill,
    ShowFileButton = false,     // the application opens and saves the reports itself
};
designer.UseTheme("Modern Light");
designer.OpenFile("/path/to/report.rdl");
```

If you never call `UseTheme`, the control uses your application's theme.

---

*This page was written with AI.*
