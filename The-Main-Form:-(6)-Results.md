The Results will display information about transactions that succeed or fail. If a transaction fails then diagnostic information about the failure will also be displayed.

When we execute the GL transaction shown in the eConnect XML display, it succeeds:

   ![Main_Form_XML_And_Results_GL_Successful](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_XML_And_Results_GL_Successful.png?raw=true "Main Form XML and Results GL Successful")

Note that there are three successful messages shown, one for each of the two line items and the third for the header. The Commit Successful Transaction checkbox is not checked, so although the transaction was executed successfully the data was not actually saved in the database.

Suppose we modify the account number in the first line item by changing the last digit from 0 to 1. Executing the transaction now will result in two error messages and one success message:

   ![Main_Form_XML_And_Results_GL_Bad_Account](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_XML_And_Results_GL_Bad_Account.png?raw=true "Main Form XML and Results GL Bad Account")
   
The first message identifies the account number in the first line item as being invalid. The second message indicates that the second line item succeeded. The third message indicates that the header failed because there was an imbalance in credits and debits due to the first line item transaction failure.

Note that leaving an element with an empty value in the editor can also cause errors. All visible elements should have a value.

## Controls
There are two Results controls: the Clear button and a Copy To Clipboard button.

   ![Main_Form_Results_Controls](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Results_Controls.png?raw=true "Main Form Results Controls")

### Clear Button
Clicking the Clear button will clear the Results. 

### Copy to Clipboard Button
Clicking the Copy To Clipboard button will copy the contents of the Results to the clipboard.