```powershell
dotnet add package Majorsilence.Reporting.RdlViewer
```

For an overview of using the viewer see [Winform Viewer](https://github.com/majorsilence/My-FyiReporting/wiki/1004---Winform-Viewer).

# CurrentPageChange Event

If you have a report viewer you can subscribe to the `PageNavigation` event to be notified every time the page changes.

```c#
using System.Windows.Forms;
using Majorsilence.Reporting.Rdl;
using Majorsilence.Reporting.RdlViewer;

class ReportForm : Form
{
    private readonly RdlViewer _rdlView;

    public ReportForm()
    {
        Height = 600;
        Width = 800;
        _rdlView = new RdlViewer();
        _rdlView.Dock = DockStyle.Fill;

        // Subscribe to page navigation event
        _rdlView.PageNavigation += (object sender, PageNavigationEventArgs e) =>
        {
            MessageBox.Show("Page Changed. Current page is: " + e.NewPage);
        };

        Controls.Add(_rdlView);
        Load += async (s, e) => await LoadReportAsync();
    }

    private async Task LoadReportAsync()
    {
        await _rdlView.SetSourceFile(new Uri(@"\path\to\your\report.rdl"));
        await _rdlView.Rebuild();
    }
}

class Program
{
    [STAThread]
    static void Main()
    {
        // One time per app instance
        RdlEngineConfig.RdlEngineConfigInit();

        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);
        Application.Run(new ReportForm());
    }
}
```

---

## Version 4 (Legacy — .NET Framework / net48)

```c#
using System.Windows.Forms;
using fyiReporting.RDL;
using fyiReporting.RdlViewer;

class Program
{
    [STAThread]
    static void Main()
    {
        System.Windows.Forms.Form frm = new System.Windows.Forms.Form();
        frm.Height = 600;
        frm.Width = 800;

        fyiReporting.RdlViewer.RdlViewer rdlView = new fyiReporting.RdlViewer.RdlViewer();
        rdlView.SourceFile = new Uri(@"\path\to\your\report.rdl");
        rdlView.Rebuild();

        rdlView.Dock = DockStyle.Fill;
        frm.Controls.Add(rdlView);

        rdlView.PageNavigation += (object sender, fyiReporting.RdlViewer.PageNavigationEventArgs e1) =>
        {
            MessageBox.Show("Page Changed. Current page is: " + e1.NewPage);
        };

        Application.Run(frm);
    }
}
```
