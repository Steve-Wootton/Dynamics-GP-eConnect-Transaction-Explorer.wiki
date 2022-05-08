# eConnect Transaction Explorer
This is a GUI front end application for Microsoft Dynamics GP eConnect.

## Overview
Microsoft Dyamics Great Plains, or simply *GP*, has an API that is referred to as *eConnect*. eConnect is based on XML-formatted messages and is primarily used to get data into GP. It more or less imitates the functionality that is available through the standard GP user interface, with some exceptions.

The eConnect Transaction Explorer is an application that allows the user to easily explore all of the available eConnect transactions, select transactions to execute and populate transaction data, and to test/execute transactions against GP, all in a convenient GUI. For example, here is a screenshot of a sample GL transaction with two distributions that has been tested successfully against a running instance of GP:

![Sample GL Transaction](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Sample_GL_Transaction.png?raw=true "Sample GL Transaction")

## Features
* Explore all eConnect transactions.
* Select any eConnect transaction to test or execute.
* Select any combination of eConnect nodes (taXXX) within the current transaction.
* Select any combination of eConnect elements (fields) to display.
* Populate the selected eConnect elements with data.
  * Date fields are selectable via a pop-up calendar.
  * Fields that are limited to a set of values, such as SOPTYPE, are selectable via a combo box.
  * Query for pre-existing data within GP, such as available Batch IDs, Currency IDs, etc.
  * Get the next available ID value for GL, RM, SOP, etc. transactions.
* Test the current eConnect transaction against GP without commiting any data.
* Errors from each eConnect nodes are reported independently of other nodes. For example, if you have a GL transaction with multiple distributions and several of the distributions have invalid account numbers or account indexes, each invalid account will be reported.
* When satisfied with the entered data, you can execute the transaction and commit the data to GP.

## Installation
1. Download and run the msi file.
  * Click Next on the installation wizard form:
  
      ![Welcome To The eConnect Transaction Explorer Installation Wizard](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Setup_1.png "Welcome To The eConnect Transaction Explorer Installation Wizard")  
   
   * Select a destination folder for the application:
  
      ![Select a Destination Folder](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Setup_2.png "Select a Destination Folder")  
   
   * Click Install to install the application:
 
      ![Install](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Setup_3.png "Install")  
   
   * Click Finish to complete the installation:
   
      ![Finish](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Setup_4.png "Finish") 
   
4. Run the eConnect Transaction Explorer application. Because this is the first time the application has been run, it needs to know how to connect to the database. The Settings form will be displayed and the database connection strings will be empty. The Settings form is described next.

## The Settings Form
The Settings form allows for the configuration of two database connection strings, the path to the application's configuration files, and settings that allow the colors of the eConnect XML display.

### Database Connection Strings
1. The application needs two database connection strings to be defined, one for the DYNAMICS database and a second for the desired company database. The DYNAMICS connection string is displayed first with the company connection string beneath.

   ![Settings Form With Connection Strings Highlighted](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Settings_Form_With_Connection_Strings_Highlighed.png?raw=true "Settings Form With Connection Strings Highlighted")  

   If you know the database connection strings for the DYNAMICS and the GP company databases, you can enter them directly into the corresponding fields. Alternatively, you can use the Data Link Properties form to build them for you. To do this, click on the Data Link Property buttons to the right of the connection string fields:
   
   ![Data Link Property Buttons Highlighted](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Settings_Form_With_Connection_String_Builder_Buttons_Highlighed.png "Data Link Property Buttons Highlighted")  
   
   #### Data Link Properties Form
   The Data Link Properties form allows you to interactively build database connection strings.
      * **Provider Tab** 
      
         Click on the Provider tab and select the appropriate database connection provider. In this example, the Microsoft OLE DB Provider for SQL Server has been chosen.

         ![Provider Tab](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Data_Link_Properties_Form_Provider_Tab.png "Provider Tab")

         Click on the Next button to move to the Connection tab.
      * **Connection Tab** 
      
         In the Connection tab, select the database server, enter the database credentials, and select the desired database.
 
         ![Connection Tab](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Data_Link_Properties_Form_Connection_Tab.png "Connection Tab")

           Click on the OK button to return to the Settings form. The database connection field will now be populated. Repeat with the other database connection field.
   
   ![Settings Form With Color Buttons Highlighted](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Settings_Form_With_Color_Buttons_Highlighed.png "Settings Form With Color Buttons Highlighted")
   
### Path to the Configuration Files
The eConnect Transaction Explorer installs several configuration files that are automatically placed in a subfolder beneath the main application folder. This configuration setting is provided in case there is a need to move these files somewhere else.

   ![Settings Form With Configuration Folder Highlighted](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Settings_Form_With_Config_Files_Folder_Highlighted.png "Settings Form With Configuration Folder Highlighted")

### eConnect XML Display Colors
The eConnecct XML Display is part of the Main form and displays the eConnect XML that will be sent to GP. These settings allow the colors to be adjusted.

   ![Settings Form With Connection Strings Populated](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Settings_Form_With_Connection_Strings_Populated.png "Settings Form With Connection Strings Populated")
   
5. The status strip at the bottom-left of the main form should show the database names that you have configured above:

   ![Status Strip with Database Names](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Status_Strip_With_Database_Names.png?raw=true "Status Strip with Database Names")

## The Main Form
The main form contains five main areas: the Header Area, the Tree Area, the Editor Area, the XML Display Area, and the Results Area.

   ![Main Form With Areas Highlighted](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_With_Areas_Highlighted.png?raw=true "Main Form With Areas Highlighted")

### The Header Area
The Header Area displays the current eConnect Schema and Transaction Type, and the current filename.

### The Tree Area
When an eConnect transaction has been selected, the contents of the eConnect transaction will be displayed in the Tree Area. Each taXXX eConnect node will be listed. These eConnect nodes can be expanded and their eConnect elements will be displayed.

Here are three examples. On the left is a GLTransactionType, which is composed of six eConnect nodes. All of the nodes are closed and none have been checked. Checked nodes will be discussed further below.

In the center is the same GLTransactionType, but the Header node has been expanded to show all of the eConnect elements. Note that the elements that are required by GP are highlighted in bold text and are checked. When starting with a clean slate, required elements are initially checked while the non-required elements are not. Any elements can be checked or unchecked as desired.

On the right is the same GLTransactionType, but this time the Line node has been expanded. This is a bit different from the Header node in that there is an extra level, with the taGLTransactionLineInsert node beneath the taGLTransactionLineInsert_Items node. This is because there can be more than one taGLTransactionLineInsert node in a transaction. All nodes that end with "\_items" can contain zero or more subnodes.

| GL Transaction - Closed | GL Transaction - Header Open | GL Transaction - Line Open | 
| ----------------------- | ---------------------------- | -------------------------- |
| ![GL Transaction - Closed](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Tree_Area_GL_Transaction_Closed.png) | ![GL Transaction - Header Open](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Tree_Area_GL_Transaction_taGLTransactionHeaderInsert_Open.png) | ![GL Transaction - Line Open](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Tree_Area_GL_Transaction_taGLTransactionLineInsert_Items_Open.png) |

### The Editor Area
#### Selecting eConnect Nodes to Edit
Checking an eConnect node in the Tree Area will cause the eConnect node to be displayed in the Editor Area. Each eConnect node is contained in its own tab.

In the following example, the taGLTransactionHeaderInsert and the taGLTransactionLineInsert_Items nodes are checked, and there is now a corresponding tab in the Editor Area for both. The currently selected tab is highlighted with yellow text.

   ![Main Form GLTransactionHeaderInsert Intial](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_GLTransactionHeaderInsert_Initial.png?raw=true "Main Form GLTransactionHeaderInsert Intial") 

   ![Main Form GLTransactionLineInsert Intial](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_GLTransactionLineInsert_Initial.png?raw=true "Main Form GLTransactionLineInsert Intial") 

Since we are starting with an empty slate, only the required elements are currently displayed in the editor. This can be changed by expanding one of the eConnect nodes in the Tree Area and checking an element. As soon as it is checked it will be displayed in the editor.

For example, the ACTNUMST and DSCRIPTN elements have been checked under the GLTransactionLineInsert node in the Tree Area, and are now displayed in the editor.

   ![Main Form GLTransactionLineInsert Account And Description Checked](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_GLTransactionLineInsert_Account_And_Description_Checked.png?raw=true "Main Form GLTransactionLineInsert Account And Description Checked") 

#### Create, Duplicate, and Delete Controls For Line Items

In eConnect, there can be more than one line item for a transaction. Therefore, the editor allows for the creation, duplication, and deletion of these line items.

> **Note that the ability to create, duplicate, and delete nodes is only available for eConnect nodes that are line item nodes.**

Looking at the GLTransactionLineInsert node in the editor, there are three icons just above the grid. From left to right, these buttons create new nodes, duplicate selected nodes, and delete selected nodes.

   ![Main Form - Editor - Create, Duplicate, And Delete Controls](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_Create_Duplicate_And_Delete_Controls.png?raw=true "Main Form - Editor - Create, Duplicate, And Delete Controls") 

##### Creating a New Node
Clicking on the create button will create a new eConnect node in the editor. This new node will not contain any data. The new node will appear beneath any existing nodes and may require you to scroll down to find. It will display the same elements as the first node.

##### Duplicating One or More Nodes
In order to duplicate an eConnect node, you must first select the node, or nodes, to duplicate and then click on the duplicate button. You select the nodes to duplicate by checking the checkbox above the node. New nodes will be created beneath any existing nodes and will be exact copies of the selected nodes.

##### Deleting One or More Nodes
Just as you need to select nodes to be duplicated, you need to select nodes to be deleted. Again, check the checkbox to the upper left of the node you want to delete, the click on the delete button. Remaining nodes may be renumbered.

#### Entering Data
The Value cells in each displayed grid allow you to enter relevant data, as defined by the contents of the type and description cells. For example, if the type is a numeric, then non-numeric data entry will be ignored.
##### General Entry
Some value cells are special purpose. These are indicated by a button on the right side of the cell. These types of cells are discussed below.
General entry cells do not have a button on the right side. These are usually string or numeric cells that allow for a wide variety of data to be entered.
##### Combo Box Values
The combo box value cells are indicated by a down-arrow button on the right side of the cell. Clicking on this down arrow button will cause the combo box list to open and display the available values. The user can then select one of the values.

Closed Combobox:

   ![Combobox Closed](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_ComboBox_Closed.png?raw=true "Combobox Closed") 
   
Open Combobox:

   ![Combobox Open](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_ComboBox_Open.png?raw=true "Combobox Open") 

Note that only those values that are described in the Description column are available to select.

##### Date Values
The date value cells are indicated by a  will present a pop-up calendar when the cell contains a date. A date value can only be entered by selecting the desired date in the calendar.

Closed Date:

   ![Date Closed](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_Date_Closed.png?raw=true "Date Closed") 
   
Open Date:

   ![Date Open](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_Date_Open.png?raw=true "Date Open") 

Note that today's date is used as a default value for a date field.

##### Get Next Value From GP
There are some data value cells that can be populated by the next available value in GP. These are indicated by a button with a curved down-arrow icon. Clicking on the button will get the next available value from GP. A popup window will appear asking for verification. Clicking on the OK button will proceed with getting the next value from GP, which will usually mean that the next value in GP will be incremented by one. Clicking on the Cancel button will cancel the operation.

Closed Next Value:

   ![Next Value Closed](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_GetNextValue_Closed.png?raw=true "Next Value Closed") 
   
Open Next Value:

   ![Next Value Open](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_GetNextValue_Open.png?raw=true "Next Value Open") 


##### Value Lookups From GP
There are some data value cells that can be populated by querying for an existing value in GP. These are indicated by a button with a magnifying glass icon. Clicking on the button will cause the Lookup form to be displayed. This is discussed further below.

Closed Lookup Value:

   ![Lookup Value Closed](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_LookupValue_Closed.png?raw=true "Lookup Value Closed") 
   
## The Lookup Form
The Lookup form allows the user to query GP for current values and to select those values when populating an eConnect transaction. In the following example, we are using the Lookup form to get a current Batch ID from GP.

Clicking on the magnifying glass on the BACHNUMB cell will open the Lookup form, which will display a list of the available Batches.
   ![Lookup Form](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Lookup_Form.png?raw=true "Lookup Form") 

### Sorting and Filtering
Each of the displayed columns is sortable and filterable. Clicking the downarrow in the column header will display the filter form, which allows the user to sort the list and to filter values.

   ![Lookup Form_Filter_Open](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Lookup_Form_Filter_Open.png?raw=true "Lookup Form Filter Open") 

### Selecting Values to Return

There are several ways to select values to return. Note that only cells in the same row will be returned. Clicking on cells in a different row will deselect any currently selected cells.

Note that values in darkened columns will not be returned by the lookup operation. There are situations where not all of the displayed information is useful and there are some cases where it can actually be detrimental.

Also, some information displayed by the Lookup form is not directly useful for eConnect transactions, but is included as it may be useful to a developer who is using the application. For example, DEX_ROW_ID and DEX_ROW_TS values are often included in the information displayed as it could be useful for the user but these values are not included in the eConnect transactions.

#### Selecting One or More Cells

  * Click on a cell will select the cell. Clicking on the cell a second time will deselect the cell.
  * Multiple cells will be selected by pressing the control key while clicking.
  * A group of cells will be selected by pressing the shift key while clicking.
  * The entire row of cells will be selected by clicking on the row header.
  * Double-clicking either a row or a cell will cause the form to close and the selected values to be returned.

   ![Lookup Form_Row_Selected](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Lookup_Form_Row_Selected.png?raw=true "Lookup Form Row Selected")
   
### What Happens to the Selected Values

The names of the returned values are used to determine which eConnect elements to populate. The returned column names are matched to eConnect elements with identical names. If only a single value, for example named BACHNUMB, is returned then this value is used to populate the eConnect node named BACHNUMB. If multiple values are returned, then each value is matched to an eConnect element with the same name.

A more complex example is a SOP Header and its customer information. Here is an empty taSopHdrIvcInsert transaction:

   ![Main Form_Editor_SopHdrIvcInsert_Empty](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_SopHdrIvcInsert_Empty.png?raw=true "Main Form Editor SopHdrIvcInsert Empty")

Clicking on the magnifying glass on the CUSTNMBR value cell will launch the Lookup form with a list of available customers. This list includes not just the customer ID (CUSTNMBR), but name, address, phone numbers, etc. In this example, we select the entire row for AARONFIT001:

   ![Lookup Form_Lookup_Customer](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Lookup_Form_Lookup_Customer.png?raw=true "Lookup Form Lookup Customer")

When we return to the main form, we will see that several eConnect elements have been populated with values that were selected in the Lookup form:

   ![Main Form_Editor_SopHdrIvcInsert_Customer_Populated](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_SopHdrIvcInsert_Customer_Populated.png?raw=true "Main Form Editor SopHdrIvcInsert Customer Populated")

## Copying Values Between eConnect Nodes

In the above example, we used the customer lookup to populate several customer related eConnect elements in the SOP header. The SOP line items also contain customer elements. Rather than having to repeat the lookup for each line item, the values in the header can be replicated to the line items. Since the header also contains other elements that are in the line items, such as the SOPTYPE, SOPNUMBE, and DOCDATE, multiple items can be replicated in one operation.

To replicate values in one eConnect node (source node), to all other nodes (target nodes), select the eConnect elements to replicate and click the Replicate button. In the following example, these elements have been selected:
  * SOPTYPE
  * DOCID
  * SOPNUMBE
  * DOCDATE
  * CUSTNMBR
  * CUSTNAME
  * ADDRESS1
  * CNTCPRSN
  * CITY
  * STATE
  * ZIPCODE
  * COUNTRY
  * PHNUMBR1
  * PHNUMBR2

   ![Main Form_Editor_SopHdrIvcInsert_Replicate_Start](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_SopHdrIvcInsert_Replicate_Start.png?raw=true "Main Form Editor SopHdrIvcInsert Replicate Start")

Looking at the line item, we can see that several of the elements have values that are replicated from the header. Unfortunately, some elements are not named consistently. For example, there are three phone number elements in the header: PHNUMBR1, PHNUMBR2, and PHNUMBR3. Those same elements in the line items are named PHONE1, PHONE2, and PHONE3. There are other cases of inconsistencies in other eConnect transactions, such as FAX and FAXNUMBER. The eConnect Transaction Explorer application uses a set of synonyms that attempt to ensure that replication of data occurs even when there are inconsistencies.

   ![Main Form_Editor_SopLineIvcInsert_Replicate_End](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_SopLineIvcInsert_Replicate_End.png?raw=true "Main Form Editor SopLineIvcInsert Replicate End")

> I have set up synonyms for the following sets of names:
> * PHONE1, PHNUMBR1
> * PHONE2, PHNUMBR2
> * PHONE3, PHNUMBR3
> * FAX, FAXNUMBER
> * ACTNUMST, AccountNumber, Account_Number
> * aaTrxDimCodeID, aaTrxCodeID
> * BCHTOTAL, DOCAMT
> I have no doubt that there are others. Please let me know what they are when you encounter them.

Two final details:
* Replication occurs whether a target node is visible or not, and whether an individual element is visible or not. Therefore, you can replicate a value and then at some later point enable a node that was not previously visible, and it will contain replicated value. In our above example with a SOP transaction, if we enabled the taSopDistribution node in the Tree to add it to the Editor, we would find that it is already populated with the values for SOPTYPE, SOPNUMBE, and CUSTNMBR. 
* Only visible items are saved to a file. Therefore, if we disable the taSopDistribution node and then save everything to a file, the file will not contain a taSopDistribution node. Loading the file back into the application will result in the taSopDistribution node being empty.


### The eConnect XML Display Area
The eConnect XML Display Area keeps a running representation of the current eConnect XML message. Changes in the Editor will be immediately reflected in the XML Display Area.
The contents of the eConnect XML Display Area are selectable and copyable, but are not modifiable.
The contents of the eConnect XML Display Area are identical to the contents of a file that has been saved by the eConnect Transaction Explorer.

#### Execute Button
Clicking on the Execute button will attempt to execute the eConnect XML. Whether the data is commited or not is controled by the Commit Successful Transaction Checkbox that is described below. The results of the execution are displayed in the Results Area.

Executing an eConnect transaction in the eConnect Transaction Explorer is a bit different than normal. Each eConnect node is executed regardless of prior errors. For example, you have an GL transaction with four line items, and the first and third line item reference non-existant account numbers. Normally, all transactions would stop after the first invalid account number was encountered. The eConnect Transaction Explorer works differently and will continue to process line items even when the first failed with an invalid account number. The end result will be two line items that failed and two others that succeeded. All of this will be displayed in the Results Area.

#### Commit Successful Transaction Checkbox
The Commit Successful Transaction checkbox controls whether the executing eConnect transaction is actually commited to the database or not. So long as the Commit Successful Transaction checkbox is not checked, the transaction will not be commited to the database. This allows the user to test various situations without actually changing the contents of the database.

#### Copy to Clipboard Button
The eConnect XML Display Area has a Copy to Clipboard button that will copy the contents of the eConnect XML Display Area to the clipboard.


#### Example - GL Transaction With Two Line Items
Here is an exmple. We have a GL transaction with a header and two line items. The contents of the Editor are reflected in the eConnect XML:

   ![Main_Form_Editor_And_XML_GLHeader](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_And_XML_GLHeader.png?raw=true "Main Form Editor and XML GLHeader")

   ![Main_Form_Editor_And_XML_GLLineItems](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_Editor_And_XML_GLLineItems.png?raw=true "Main Form Editor and XML GLLineItems")

### The Results Area

The Results Area will display information about transactions that succeed or fail, and if they failed then why they failed.

When we execute the GL transaction above, it succeeds:

   ![Main_Form_XML_And_Results_GL_Successful](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_XML_And_Results_GL_Successful.png?raw=true "Main Form XML and Results GL Successful")

Note that there are three successul messages shown, one for each of the two line items and the third for the header. The Commit Successful Transaction checkbox is not checked, so although the transaction was executed the data was not actually saved in the database.

Suppose we modify the account number in the first line item by changing the last digit from 0 to 1. Executing the transaction now will result in two error messages and one success message:

   ![Main_Form_XML_And_Results_GL_Bad_Account](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Main_Form_XML_And_Results_GL_Bad_Account.png?raw=true "Main Form XML and Results GL Bad Account")
   
The first message identifies the account number in the first line item as being invalid. The second message indicates that the second line item succeeded. The third message indicates that the header failed because there was an imbalance in credits and debits due to the first line item transaction failure.

Note that leaving an element with an empty value can also cause errors. All visible elements should have a value.

#### Copy to Clipboard Button
The Results Area has a Copy to Clipboard button that will copy the contents of the Results Area to the clipboard.

## Main Menu
### File
#### Load eConnect File
This will load a standard eConnect XML file into the eConnect Transaction Explorer. This file can be a file that has been created by the eConnect Transation Explorer or by some other application.

If the application is currently editing another eConnect transaction, the user will be prompted to save it before loading the new file.

#### Save eConnect File
This will save the current contents of the eConnect Transaction Explorer to a standard eConnect XML file. If the contents have not been saved to a file, the application will prompt for the folder and filename. If the file already exists, it will be overwritten.

#### Save eConnect File As...
This will save the current contents of the eConnect Transaction Explorer to a standard eConnect XML file. The application will prompt for the folder and filename.

### eConnect Transactions
This will create a new, empty eConnect transation. If the application is currently editing another eConnect transaction, the user will be prompted to save it before editing a new transaction.

Clicking on eConnect Transactions in the main menu will cause a dropdown menu to appear. This menu will contain a list of transaction schemas. Each schema  has an additional dropdown menu with a list of possible transaction types. Selecting one will populate the Tree with the set of eConnect nodes for the selected transaction type. None of the eConnect nodes will be selected, and the Editor, eConnect XML, and Results Areas will be empty. The Header will display the current schema and transaction type.

Below is an example showing the "GL - General Ledger" schema selected and the submenu of available GL transaction types.

   ![Select eConnect Transactions](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Select_eConnect_Transaction.png?raw=true "Select eConnect Transactions") 
   

