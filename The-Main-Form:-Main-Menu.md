The Main Menu contains three selections: File, Edit, and eConnect Transactions.

# File

   ![Main Menu - File](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Main_Menu_File.png?raw=true "Main Menu - File") 

## Load eConnect File
This will load a standard eConnect XML file into the eConnect Transaction Explorer. This file can be a file that has been created by the eConnect Transation Explorer or by some other application.

If the application is currently editing another eConnect transaction, the user will be prompted to save it before loading the new file.

## Save eConnect File
This will save the current contents of the eConnect Transaction Explorer to a standard eConnect XML file. If the contents have not been saved to a file, the application will prompt for the folder and filename. If the file already exists, it will be overwritten.

## Save eConnect File As...
This will save the current contents of the eConnect Transaction Explorer to a standard eConnect XML file. The application will prompt for the folder and filename.

## Close
Clicking this will close the application.

# Edit

   ![Main Menu - Edit](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Main_Menu_Edit.png?raw=true "Main Menu - Edit") 

## Settings
Selecting Edit->Settings will launch the Settings Form, which is described in a separate section.

# eConnect Transactions
This will create a new, empty eConnect transation. If the application is currently editing another eConnect transaction, the user will be prompted to save it before editing a new transaction.

Clicking on eConnect Transactions in the main menu will cause a dropdown menu to appear. This menu will contain a list of transaction schemas. Each schema  has an additional dropdown menu with a list of possible transaction types. Selecting one will populate the Tree with the set of eConnect nodes for the selected transaction type. None of the eConnect nodes will be selected, and the Editor, eConnect XML, and Results Areas will be empty. The Header will display the current schema and transaction type.

Below is an example showing the "GL - General Ledger" schema selected and the submenu of available GL transaction types.

   ![Select eConnect Transactions](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Select_eConnect_Transaction.png?raw=true "Select eConnect Transactions") 
   
Selecting a new eConnect transaction while an eConnect transaction is currently loaded will result in a request to save the current transaction, but only if there have been changes made to the current transaction.