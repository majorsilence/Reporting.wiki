# Drill-through Reports

Drill-through lets someone click a value in one report to open a second, more detailed report. For example, clicking a
customer's name in a summary opens that customer's orders.

> **Use a hyperlink for this.** RDL also has a **Drill Through** action, and the designer lets you choose it, but in
> 26.0.10 and 27.0.0-alpha.23 it doesn't work: the viewers don't make it clickable, PDF files leave it out, and HTML files
> get a link with the wrong parameter values.

* [1. Add the link to the summary report](#1-add-the-link-to-the-summary-report)
* [2. Set up the detail report](#2-set-up-the-detail-report)
* [3. Open the detail report from your application](#3-open-the-detail-report-from-your-application)
* [Avalonia viewer](#avalonia-viewer)
* [PDF, HTML and web applications](#pdf-html-and-web-applications)
* [Drill-through or sub-report?](#drill-through-or-sub-report)

## 1. Add the link to the summary report

1. Open the summary report in the designer.
2. Right-click the text box that should be clickable and choose **Properties**.
3. On the **Interactivity** tab, choose **Hyperlink** and enter an expression like this one:

```vb
="report:Orders?CustomerId=" & {CustomerId}
```

`report:` is a name made up for this example, so your application can tell these links from ordinary web links. `Orders` is
the name of the detail report. To pass more values, join them with `&`, and use `EscapeDataString` on text:

```vb
="report:Orders?CustomerId=" & {CustomerId} & "&Region=" & EscapeDataString({Region})
```

## 2. Set up the detail report

Give the detail report a [parameter](https://github.com/majorsilence/Reporting/wiki/Report-Parameters) for each value in the link, and use it in the query:

```sql
SELECT OrderId, Amount, OrderDate
FROM Orders
WHERE CustomerId = @CustomerId
```

## 3. Open the detail report from your application

The viewer raises its `Hyperlink` event when someone clicks a link. This form opens the detail report in a new window:

```c#
using System.Windows.Forms;     // 27.x: using Majorsilence.Forms;
using Majorsilence.Reporting.Rdl;
using Majorsilence.Reporting.RdlViewer;

public class SummaryForm : Form
{
    private readonly RdlViewer _viewer = new RdlViewer { Dock = DockStyle.Fill };

    public SummaryForm(string rdlPath)
    {
        Controls.Add(_viewer);
        _viewer.Hyperlink += Viewer_Hyperlink;
        Load += async (s, e) =>
        {
            await _viewer.SetSourceFile(new Uri(rdlPath));
            await _viewer.Rebuild();
        };
    }

    private async void Viewer_Hyperlink(object sender, HyperlinkEventArgs e)
    {
        var link = new Uri(e.Hyperlink);
        if (link.Scheme != "report")
            return;             // an ordinary link

        e.Cancel = true;        // stop the viewer from trying to open it itself

        var values = System.Web.HttpUtility.ParseQueryString(link.Query);
        var parameters = new Dictionary<string, string>();
        foreach (string name in values)
            parameters[name] = values[name];

        var detail = new RdlViewer { Dock = DockStyle.Fill };
        var window = new Form { Text = "Orders", Width = 900, Height = 700 };
        window.Controls.Add(detail);
        window.Show();

        // link.AbsolutePath is the report's name, "Orders" in this example
        await detail.SetSourceFile(new Uri(Path.Combine(@"C:\reports", link.AbsolutePath + ".rdl")));
        detail.SetReportParameters(parameters);
        await detail.Rebuild();
    }
}
```

Call `RdlEngineConfig.RdlEngineConfigInit()` once when your application starts. Set `e.Cancel` before the first `await`, or
the viewer will already have tried to open the link.

See [Hyperlink Custom Action](https://github.com/majorsilence/Reporting/wiki/Hyperlink-Custom-Action) for a smaller example with screenshots.

## Avalonia viewer

`AvaloniaReportViewer` opens links itself with the operating system and has no event for them. Link to a web address, such as
a page in your own web application, instead of a made-up name like `report:`.

## PDF, HTML and web applications

Hyperlinks also work in PDF and HTML files. A `report:` link won't open from there, so use the address of a page that shows
the detail report:

```vb
="https://example.com/reports/orders.pdf?customerId=" & {CustomerId}
```

[ASP.NET Core MVC](https://github.com/majorsilence/Reporting/wiki/ASP-NET-Core-MVC#custom-controller-approach) has a controller that returns a report as a PDF
and takes its parameters from the address.

## Drill-through or sub-report?

| | Drill-through | Sub-report |
|--|--------------|------------|
| Detail shown | After a click | Always, inside the main report |
| Runs the detail query | Only for what is clicked | For every row that contains it |
| Good for | Exploring on screen | Printed or saved reports that need everything |

See [Sub-reports](https://github.com/majorsilence/Reporting/wiki/Subreports).
