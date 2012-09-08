To insert a barcode or QR code in a report open a report in the report designer, right click a location on the report.  In the popup menu go to Insert and select one of the following options:

* BarCode EAN-13...
* BarCode Bookland...
* QR Code...
* BarCode39...
* BarCodeEAN8...

Once the bar code has been inserted select it, right click and select properties.  Now set the bar codes value.  If you wish to use a field value such as 

```
=Fields!FirstName.Value
```

you must manually edit the XML by select the RDL Text tab and finding the barcodes CustomReportItem.  Once found you need to move it into either the &lt;List&gt; or &lt;Table&gt; &lt;/ReportItems&gt; that is in the report.


See the screenshots below for a visual walk through.

Insert bar code menu option
![Insert Barcode Menu Option](images/barcodes/InsertQrCode.png)

Set barcode value
![Barcode value](images/barcodes/QrCodeEnterValue.png)

Barcode value from list or table field
![Barcode value from list or table field](images/barcodes/QrCodeValueFromField.png)

Barcode original XML with no access to field values
![Barcode original XML with no access to field values](images/barcodes/QrCodeOriginalXmlLocation.png)

Barcode with access to field value
![Barcode with access to field value](images/barcodes/QrCodeHasAccessToListValues.png)