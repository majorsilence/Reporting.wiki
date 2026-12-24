To insert a barcode or QR code in a report open a report in the report designer, right click a location on the report.  In the popup menu go to Insert and select one of the following options.   An updated list can always be found in the CustomReportItems section of [RdlEngineConfig.xml](https://github.com/majorsilence/Reporting/blob/master/RdlEngine/RdlEngineConfig.xml#L176).

## `<Source>Embedded</Source>`

Every `<CustomReportItem>` that renders a barcode or QR code should include `<Source>Embedded</Source>`. Without it, HTML exports write the barcode image to an external file alongside the HTML output. With it, the image is base64-encoded and embedded directly in the HTML as a data URI, producing a single self-contained file.

```xml
<CustomReportItem Name="...">
  <Type>QrCode</Type>
  ...
  <CustomProperties>...</CustomProperties>
  <Source>Embedded</Source>   <!-- embed image in HTML instead of writing an external file -->
</CustomReportItem>
```

This has no effect on PDF, Excel, or other non-HTML output formats.

* `BarCode EAN-13`
* `BarCode Bookland`
* `QR Code`
```xml
<CustomReportItem Name="PLACEHOLDER_NAME">
  <Type>Qr Code</Type>
  <Height>30.91mm</Height>
  <Width>30.91mm</Width>
    <CustomProperties>
      <CustomProperty>
        <Name>Code</Name>
        <Value>=Fields!PLACEHOLDER_FIELD.Value</Value>
      </CustomProperty>
    </CustomProperties>
  <Left>1.13pt</Left>
  <Top>0.75pt</Top>
  <Source>Embedded</Source>
</CustomReportItem>
```
* `BarCode39`
```xml
<CustomReportItem Name="PLACEHOLDER_NAME">
  <Type>BarCode39</Type>
  <Height>30.91mm</Height>
  <Width>60.91mm</Width>
    <CustomProperties>
      <CustomProperty>
        <Name>Code</Name>
        <Value>=Fields!PLACEHOLDER_FIELD.Value</Value>
      </CustomProperty>
    </CustomProperties>
  <Left>1.13pt</Left>
  <Top>0.75pt</Top>
  <Source>Embedded</Source>
</CustomReportItem>
```
* `BarCodeEAN8`
```xml
<CustomReportItem Name="PLACEHOLDER_NAME">
  <Type>BarCodeEAN8</Type>
  <Height>30.91mm</Height>
  <Width>60.91mm</Width>
    <CustomProperties>
      <CustomProperty>
        <Name>Code</Name>
        <Value>=Fields!PLACEHOLDER_FIELD.Value</Value>
      </CustomProperty>
    </CustomProperties>
  <Left>1.13pt</Left>
  <Top>0.75pt</Top>
  <Source>Embedded</Source>
</CustomReportItem>
```

* `AztecCode`
```xml
<CustomReportItem Name="PLACEHOLDER_NAME">
  <Type>AztecCode</Type>
  <Height>30.91mm</Height>
  <Width>60.91mm</Width>
    <CustomProperties>
      <CustomProperty>
        <Name>Code</Name>
        <Value>=Fields!PLACEHOLDER_FIELD.Value</Value>
      </CustomProperty>
    </CustomProperties>
  <Left>1.13pt</Left>
  <Top>0.75pt</Top>
  <Source>Embedded</Source>
</CustomReportItem>
```
* `BarCode128`
```xml
<CustomReportItem Name="PLACEHOLDER_NAME">
  <Type>BarCode128</Type>
  <Height>30.91mm</Height>
  <Width>60.91mm</Width>
    <CustomProperties>
      <CustomProperty>
        <Name>Code</Name>
        <Value>=Fields!PLACEHOLDER_FIELD.Value</Value>
      </CustomProperty>
    </CustomProperties>
  <Left>1.13pt</Left>
  <Top>0.75pt</Top>
  <Source>Embedded</Source>
</CustomReportItem>
```
* `ITF-14`
```xml
<CustomReportItem Name="PLACEHOLDER_NAME">
  <Type>ITF-14</Type>
  <Height>39mm</Height>
  <Width>78mm</Width>
    <CustomProperties>
      <CustomProperty>
        <Name>ITF14</Name>
        <Value>=Fields!PLACEHOLDER_FIELD.Value</Value>
      </CustomProperty>
    </CustomProperties>
  <Left>1.13pt</Left>
  <Top>0.75pt</Top>
  <Source>Embedded</Source>
</CustomReportItem>
```
> **Note:** The property name is `ITF14` (not `Code`). The value must be exactly 13 or 14 digits. Use landscape dimensions — approximately 78 mm × 39 mm for the optimal size.

* `Pdf417`
```xml
<CustomReportItem Name="PLACEHOLDER_NAME">
  <Type>Pdf417</Type>
  <Height>30.91mm</Height>
  <Width>60.91mm</Width>
    <CustomProperties>
      <CustomProperty>
        <Name>Code</Name>
        <Value>=Fields!PLACEHOLDER_FIELD.Value</Value>
      </CustomProperty>
    </CustomProperties>
  <Left>1.13pt</Left>
  <Top>0.75pt</Top>
  <Source>Embedded</Source>
</CustomReportItem>
```
* `DataMatrix`
```xml
<CustomReportItem Name="PLACEHOLDER_NAME">
  <Type>DataMatrix</Type>
  <Height>30.91mm</Height>
  <Width>60.91mm</Width>
    <CustomProperties>
      <CustomProperty>
        <Name>Code</Name>
        <Value>=Fields!PLACEHOLDER_FIELD.Value</Value>
      </CustomProperty>
    </CustomProperties>
  <Left>1.13pt</Left>
  <Top>0.75pt</Top>
  <Source>Embedded</Source>
</CustomReportItem>
```

Once the bar code has been inserted select it, right click and select properties.  Now set the bar codes value.  If you wish to use a field value such as 

```
=Fields!FirstName.Value
```

you must manually edit the XML by select the RDL Text tab and finding the barcodes CustomReportItem.  Once found you need to move it into either the &lt;List&gt; or &lt;Table&gt; &lt;/ReportItems&gt; that is in the report.


See the screenshots below for a visual walk through.

Insert bar code menu option.
![Insert Barcode Menu Option](images/barcodes/InsertQrCode.png)

Set barcode value.  In this screenshot you can see the QR code is having its value set.
![Barcode value](images/barcodes/QrCodeEnterValue.png)

This screenshot shows that the QR code value is set to come from a data field on the report.   However before this will work the xml must manually be edited to move the QR code into the List or Table that the data field is a member of.
![Barcode value from list or table field](images/barcodes/QrCodeValueFromField.png)

This screenshot shows the xml before the QR code before the CustomReportItem has been moved into the reports List data.
![Barcode original XML with no access to field values](images/barcodes/QrCodeOriginalXmlLocation.png)

This screenshot is the xml code after the CustomReportItem has been moved into the reports List ReportItems and can now be run to produce a QR code for each row displayed on the report.
![Barcode with access to field value](images/barcodes/QrCodeHasAccessToListValues.png)

# Related

Also see the CustomReportItems/QrCode use in the [Reports_ChainedTest.cs](https://github.com/majorsilence/Reporting/blob/master/RdlCreator.Tests/Reports_ChainedTest.cs#L238) and [Reports_ManualDefinitionTest.cs](https://github.com/majorsilence/Reporting/blob/master/RdlCreator.Tests/Reports_ManualDefinitionTest.cs#L240) tests via Majorsilence.Reporting.RdlCreator.