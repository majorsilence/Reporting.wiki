# The report viewer and reader (27.x)

> **27.x only (the `main` branch, currently a pre-release).** For the current 26.x packages, see
> [WinForms Viewer](WinForms-Viewer) and [Viewer Toolbar Control](Viewer-and-Toolstrip).

The viewer control (`RdlViewer`), its toolbar (`ViewerToolstrip`) and the reader application have a new interface in 27.x.

* [The reader application](#the-reader-application)
* [What the viewer shows](#what-the-viewer-shows)
* [The toolbar](#the-toolbar)
* [Themes](#themes)
* [New members](#new-members)
* [Upgrading an application that embeds the viewer](#upgrading-an-application-that-embeds-the-viewer)

## The reader application

![The report reader](images/27x/reader-light.png)

Each open report has a tab. The **Home** tab has opening, exporting, printing, pages, zoom, find, and buttons to show or hide
the document map, page thumbnails and parameters. The **View** tab has the page layouts (single page, continuous, facing,
continuous facing).

| Key | Action |
|---|---|
| Ctrl+O, Ctrl+S, Ctrl+P | Open, save as, print |
| Ctrl+F, Ctrl+C | Find, copy |
| Ctrl+W, Ctrl+Shift+W | Close the report, close all |
| Ctrl+Q | Exit |

## What the viewer shows

Where the pages go, the viewer now says what is happening:

| State | What you see |
|---|---|
| No report | "No report open" |
| Running | What it is doing, how long it has taken, and **Cancel** |
| A parameter has no value | The parameters to fill in, before the report runs |
| Stopped | "The report was stopped", and **Run again** |
| Failed | "The report could not be rendered" with the reason, **Try again** and **Copy details** |

**Copy details** copies every message, including warnings and stack traces. Use it when you report a problem.

**Cancel** returns at once and discards the result. It can't interrupt a query that has already started, which finishes in the
background.

## The toolbar

`ViewerToolstrip` is created as before, with the viewer as its argument or through its `Viewer` property:

```csharp
using Majorsilence.Forms;
using Majorsilence.Reporting.RdlViewer;

var viewer = new RdlViewer { Dock = DockStyle.Fill };
var toolbar = new ViewerToolstrip(viewer) { Dock = DockStyle.Top };
form.Controls.Add(viewer);
form.Controls.Add(toolbar);

await viewer.SetSourceFile(new Uri("/path/to/report.rdl"));
```

It has: Open, Export, Print, first, previous, next and last page, a box to type a page number in, zoom out, a zoom menu, zoom in,
Find, and at the right-hand end select and copy text, document map, page thumbnails and warnings.

Export replaces the old Save button.

## Themes

```csharp
viewer.UseTheme("Modern Dark");
toolbar.ThemeScope = viewer.ThemeScope;     // the toolbar follows the viewer
```

The names are Modern Light, Modern Dark, Default, Light, Dark, Classic and Aero, or `"Custom"` with the path of a CSS file.
A theme that can't be read never throws: the viewer uses Default, and the result says why. If you never call `UseTheme`, the
viewer uses your application's theme. The report's pages are not themed.

![The report reader in Modern Dark](images/27x/reader-dark.png)

## New members

| Member | Default | What it does |
|---|---|---|
| `ShowThumbnails` | `false` | Shows small pictures of the pages. Click one to go to that page. |
| `ThumbnailsWidth` | `160` | Width of the thumbnails, in pixels |
| `ShowProgress` | `true` | Shows progress and Cancel in the viewer when a report takes more than a moment |
| `UseTheme`, `UseThemeCss` | | Gives the viewer its own theme |

## Upgrading an application that embeds the viewer

Coming from 26.x, start with [Hosting the viewer and designer](27x-Hosting-Controls). If you already use a 27.x
pre-release, these are the changes to look for:

* **`ShowWaitDialog` is now `false` by default**, because the viewer shows progress itself. Set it to `true` to get the dialog back.
* **A malformed report no longer throws.** The viewer shows the error. A file that doesn't exist still throws.
* **A report that needs a parameter value asks for it** before it is displayed.
* **`ChromeColors.FromToken` takes a `System.Drawing.Color`**, not an `SKColor`. Code that calls it must be changed.

---

*This page was written with AI.*
