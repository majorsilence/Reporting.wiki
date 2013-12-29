See [Sample Hyperlink Custom Action](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/SampleAppHyperLinkCustomAction) example

You can pass information from your report, if viewed in the .net control, back to your application.  To do this select a field and change the action to hyperlink.

## Select Field
![Select report field](images/hyperlinks/01-select-field.png)

Once you have selected the field click action button and select hyperlink.
![Add hyperlink action](images/hyperlinks/02-add-hyperlink-action.png)

Write you expression hyperlink expression.
![Write hyperlink expression](images/hyperlinks/03-write-hyperlink-expression.png)

If you write your expression in a uri format you can use the .net Uri class to easily read the data.

Code that handles the above screenshot hyper links.

```c#

```