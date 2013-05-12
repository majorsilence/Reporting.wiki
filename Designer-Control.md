The My-FyiReporting designer control can be used from a windows forms or wpf application.

Make sure to add references to
* DataProviders
* RdlCri
* RdlEngine
* RdlViewer
* RdlDesigner

If you are adding to a WPF application also make sure you add references to
* System.Windows.Forms
* WindowsFormsIntegration

One last note, as with any project make sure RdlEngineConfig.xml is copied to your bin directory and the correct path to the data providers dll is set. See [Database Providers Howto](https://github.com/majorsilence/My-FyiReporting/wiki/Database-Providers-Howto).

See https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/SampleDesignerControl for a fully working winform and WPF example.

C# winform example
```c#
        [STAThread]
        static void Main()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            Form frm = new Form();
            fyiReporting.RdlDesign.RdlUserControl ctl = new fyiReporting.RdlDesign.RdlUserControl();
            ctl.OpenFile(@"The path to the rdl file.rdl");
            ctl.Dock = DockStyle.Fill;
            frm.Controls.Add(ctl);

            Application.Run(frm);

        }
```