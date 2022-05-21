The eConnect XML keeps a running representation of the current eConnect XML message. Changes in the Editor will be immediately reflected in the XML.

The contents of the eConnect XML Display Area are selectable and copyable, but are not modifiable.
The contents of the eConnect XML Display Area are identical to the contents of a file that has been saved by the eConnect Transaction Explorer.

## Controls
There are three eConnect controls: the Execute button, the Clear button and a Copy To Clipboard button.

   ![Main_Form_eConnect_XML_Controls](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_eConnect_XML_Controls.png?raw=true "Main Form eConnect XML Controls")

### Execute Button
Clicking on the Execute button will attempt to execute the eConnect XML. Whether the data is commited or not is controled by the Commit Successful Transaction Checkbox that is described below. The results of the execution are displayed in the Results Area.

Executing an eConnect transaction in the eConnect Transaction Explorer is a bit different than normal. Each eConnect node is executed regardless of prior errors. For example, you have an GL transaction with four line items, and the first and third line item reference non-existant account numbers. Normally, all transactions would stop after the first invalid account number was encountered. The eConnect Transaction Explorer works differently and will continue to process line items even when the first failed with an invalid account number. The end result will be two line items that failed and two others that succeeded. All of this will be displayed in the Results Area.

### Commit Successful Transaction Checkbox
The Commit Successful Transaction checkbox controls whether the executing eConnect transaction is actually commited to the database or not. So long as the Commit Successful Transaction checkbox is not checked, the transaction will not be commited to the database. This allows the user to test various situations without actually changing the contents of the database.

### Copy to Clipboard Button
The eConnect XML Display Area has a Copy to Clipboard button that will copy the contents of the eConnect XML Display to the clipboard.

## Example - GL Transaction With Two Line Items
Here is an exmple. We have a GL transaction with a header and two line items. The contents of the Editor are reflected in the eConnect XML:

Here is the header in the Editor and in the eConnect XML:
   ![Main_Form_Editor_And_XML_GLHeader](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_And_XML_GLHeader.png?raw=true "Main Form Editor and XML GLHeader")

Here are the line items in the Editor and in the eConnect XML:
   ![Main_Form_Editor_And_XML_GLLineItems](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_And_XML_GLLineItems.png?raw=true "Main Form Editor and XML GLLineItems")
