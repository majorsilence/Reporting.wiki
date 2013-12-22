write me

```c#
using System.Windows.Forms;
using fyiReporting;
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

		// Page Count Event
		rdlView.CurrentPageChange += (object o, fyiReporting.RdlViewer.PageChangeEventArgs e1) =>
		{
			MessageBox.Show("Page Changed. Current page is: " + e1.CurrentPage);
		};

		Application.Run(frm);
	}
}
```