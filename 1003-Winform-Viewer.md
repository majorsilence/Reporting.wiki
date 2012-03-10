First add DataProviders.dll, RdlCri.dll, RdlEngine.dll, and RdlViewer.dll as references to your project.  Next make sure RdlEngineConfig.xml is part of your project.  Set build action to "None" and Copy to output directory to "Copy if newer".

'''C#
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

            rdlView.Dock = DockStyle.Fill;
            frm.Controls.Add(rdlView);

            Application.Run(frm);
        }
    }
```