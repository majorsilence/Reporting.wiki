This will be a brief overview of how to display a myfyireporting report on an asp.net page.

See the [sample project asp.net example](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/SampleAspDotNet).  Remember to update the example included report path to the sqlite database file to the path on your computer.

First step is to add these references to your web project
* DataProviders
* RdlCri
* RdlEngine
* RdlAsp

Also make sure you have RdlEngineConfig.xml in your project and the path for your needed data provider set correctly.

This example will be making use of the control that was provided by the original fyireporting project.  This control is in the RdlAsp project and requires that in your web project that you have page called ShowReport.aspx.


