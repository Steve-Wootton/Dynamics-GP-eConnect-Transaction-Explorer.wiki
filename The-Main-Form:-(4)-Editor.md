The Editor is the most complex part of the user interface. It is where the values for eConnect nodes and elements are entered.

# Editor Columns

   ![Main Form Editor Columns](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_Columns.png?raw=true "Main Form Editor Columns") 

## Element Number
This is the element number of each displayed element. Note that the numbers may not be contiguous due to some elements not being displayed. Element numbers start at zero and go up.
## Name
The element's name.
## Value
The element's value.
## Lookup/Get Next Value
If there is a button displayed in the Value column, it will be used to select a value to use for this element. Details about the different selection types are below.
## Data Type
The element's data type.
## Default Value
A default value for the element. Not all elements have default values, especially required elements.
## Required
Whether the element is required. Y = Required, N = Not required.
## Description
This is the description that was provided by Microsoft in the eConnect manuals.


# Selecting eConnect Nodes to Edit
Checking an eConnect node in the Tree will cause the eConnect node to be displayed in the Editor. Each eConnect node is contained in its own Editor tab.

Simple nodes, such as header nodes, have only one level in the Tree. Checking the checkbox for the node in the Tree will add the node to the editor.

Line item nodes have an extra level in the Tree. The checkbox for this extra level will automatically follow the checked status of the main checkbox.

In the following example, the taGLTransactionHeaderInsert and the taGLTransactionLineInsert_Items nodes are checked, and there are now corresponding tabs in the Editor for both. The currently selected tab is highlighted with yellow text.

   ![Main Form GLTransactionHeaderInsert Intial](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_GLTransactionHeaderInsert_Initial.png?raw=true "Main Form GLTransactionHeaderInsert Intial") 

   ![Main Form GLTransactionLineInsert Intial](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_GLTransactionLineInsert_Initial.png?raw=true "Main Form GLTransactionLineInsert Intial") 

Since we are just starting with the transaction, only the required elements are currently displayed in the editor. This can be changed by expanding one of the eConnect nodes in the Tree and checking an element. As soon as it is checked it will be displayed in the editor.

For example, the ACTNUMST and DSCRIPTN elements have been checked under the GLTransactionLineInsert node in the Tree, and are now displayed in the editor.

   ![Main Form GLTransactionLineInsert Account And Description Checked](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_GLTransactionLineInsert_Account_And_Description_Checked.png?raw=true "Main Form GLTransactionLineInsert Account And Description Checked") 

Note that required elements are displayed with bold text and a darker background while normal elements are displayed with regular text and a lighter background.

# Entering Data into a Value Cell
The Value cells in each displayed grid allow you to enter relevant data, as defined by the contents of the type and description cells. For example, if the type is a numeric, then non-numeric data entry will be ignored.

## General Entry
Some value cells are special purpose. These are indicated by a button with an icon on the right side of the value cell. These types of cells are discussed below.

General entry cells do not have a button on the right side. These are usually string or numeric cells that allow for a wide variety of data to be entered. To enter or modify a value in these cells, simply click in the cell and type.

## Combo Box Values
The combo box value cells are indicated by a down-arrow button on the right side of the cell. Clicking on this down arrow button will cause the combo box list to open and display the available values. The user can then select one of the values.

Closed Combobox:

   ![Combobox Closed](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_ComboBox_Closed.png?raw=true "Combobox Closed") 
   
Open Combobox:

   ![Combobox Open](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_ComboBox_Open.png?raw=true "Combobox Open") 

Note that only those values that are described in the Description column are available to select.

## Date Values
The date value cells are indicated by a  will present a pop-up calendar when the cell contains a date. A date value can only be entered by selecting the desired date in the calendar.

Closed Date:

   ![Date Closed](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_Date_Closed.png?raw=true "Date Closed") 
   
Open Date:

   ![Date Open](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_Date_Open.png?raw=true "Date Open") 

Note that today's date is used as a default value for a date field.

## Get Next Value From GP
There are some data value cells that can be populated by the next available value in GP, such as the GL number or the next SOP number. These are indicated by a button with a curved down-arrow icon. Clicking on the button will get the next available value from GP. 

   ![Next Value Closed](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_GetNextValue_Closed.png?raw=true "Next Value Closed") 
   
A popup window will appear asking for verification. Clicking on the OK button will proceed with getting the next value from GP, which will usually mean that the next value in GP will be incremented by one. Clicking on the Cancel button will cancel the operation.

   ![Next Value Open](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_GetNextValue_Open.png?raw=true "Next Value Open") 

## Value Lookups From GP
There are some data value cells that can be populated by querying for an existing value in GP, such as customer information, tax information, etc. These are indicated by a button with a magnifying glass icon. Clicking on the button will cause the Lookup form to be displayed. 

   ![Lookup Value Closed](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_LookupValue_Closed.png?raw=true "Lookup Value Closed") 

Please refer to the The Lookup Form page for more information about how the Lookup form works.
# Line Item Nodes
In eConnect, there can be more than one line item for a transaction. Therefore, the editor allows for the creation, duplication, and deletion of these line items.

> **Note that the ability to create, duplicate, and delete nodes is only available for eConnect line item nodes.**

## Selected Checkbox and Item Number For Line Items
In the upper-left corner of each line item node in the Editor there is a checkbox and a number:

   ![Main Form - Editor - Selected Checkbox And Item Number](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_GLTransactionLineInsert_Initial_Selected_Checkbox_and_Item_Number.png?raw=true "Main Form - Editor - Selected Checkbox and Item Number") 

The checkbox is for selecting line items for duplication or deletion while the number is the index of the item. The first line item has a number of zero, the second line item has a number of one, and so on. Deleting a line item will cause subsequent line items to be renumbered.

## Create, Duplicate, and Delete Controls For Line Items

Looking at the GLTransactionLineInsert node in the editor, there are three icons just above the grid. From left to right, these buttons create new nodes, duplicate selected nodes, and delete selected nodes.

   ![Main Form - Editor - Create, Duplicate, And Delete Controls](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_Create_Duplicate_And_Delete_Controls.png?raw=true "Main Form - Editor - Create, Duplicate, And Delete Controls") 

These icons are disabled and are grayed out for non-line item nodes.

### Creating a New Node
Clicking on the create button will create a new eConnect node in the editor. This new node will not contain any data. The new node will appear beneath any existing nodes and may require you to scroll down to find it.

### Duplicating One or More Nodes
In order to duplicate an eConnect node, you must first select the node, or nodes, to duplicate and then click on the duplicate button. You select the nodes to duplicate by checking the checkbox above the node. New nodes will be created beneath any existing nodes and will contain the same data as the selected nodes. Note that you can select any or all nodes to be duplicated.

### Deleting One or More Nodes
In order to delete an eConnect node, you must first select the node, or nodes, to delete and then click on the delete button. You select the nodes to delete by checking the checkbox above the node. Subsequent nodes will be renumbered.



# Copying Values Between eConnect Nodes

Data that is entered for one eConnect node often must be replicated to other eConnect nodes. For example, header nodes often contain values that must match values in line item nodes. Manually entering the same information in several places can be tedious and error prone.

To simplify this process, values can easily be replicated. In the following example, values that have been used to populate a SOP header will be replicated to each of the line items.

To replicate values in one eConnect node (source node), to all other nodes (target nodes), select the elements to replicate and click the Replicate button. In the following example, these elements have been selected:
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

   ![Main Form_Editor_SopHdrIvcInsert_Replicate_Start](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_SopHdrIvcInsert_Replicate_Start.png?raw=true "Main Form Editor SopHdrIvcInsert Replicate Start")

Looking at the line item, we can see that several of the elements have values that are replicated from the header. Unfortunately, some elements are not named consistently. For example, there are three phone number elements in the header: PHNUMBR1, PHNUMBR2, and PHNUMBR3. Those same elements in the line items are named PHONE1, PHONE2, and PHONE3. There are other cases of inconsistencies in other eConnect transactions, such as FAX and FAXNUMBER. The eConnect Transaction Explorer application uses a set of synonyms that attempt to ensure that replication of data occurs even when there are inconsistencies.

   ![Main Form_Editor_SopLineIvcInsert_Replicate_End](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Editor_SopLineIvcInsert_Replicate_End.png?raw=true "Main Form Editor SopLineIvcInsert Replicate End")

> Note that I have set up synonyms for the following sets of names:
> * PHONE1, PHNUMBR1
> * PHONE2, PHNUMBR2
> * PHONE3, PHNUMBR3
> * FAX, FAXNUMBER
> * ACTNUMST, AccountNumber, Account_Number
> * aaTrxDimCodeID, aaTrxCodeID
> * BCHTOTAL, DOCAMT
> I have no doubt that there are others. Please let me know what they are when you encounter them.

Three final details:
* Replication occurs whether a target node is visible or not, and whether an individual element is visible or not. Therefore, you can replicate a value and then at some later point enable a node that was not previously visible, and it will contain replicated value. In our above example with a SOP transaction, if we enabled the taSopDistribution node in the Tree to add it to the Editor, we would find that it is already populated with the values for SOPTYPE, SOPNUMBE, and CUSTNMBR. 
* Only visible items are retained when saving to a file. Therefore, if we disable the taSopDistribution node and then save to a file, the file will not contain a taSopDistribution node. Loading the file back into the application will result in the taSopDistribution node being empty. Now, if the taSopDistribution node is enabled it not contain any of the replicated values.
* There are no restrictions on which nodes are the source nodes for a replication. We could have just as easily replicated data from a line item instead of a header. Note that care should be taken when replicating from a line item. If each line item should have unique data for a particular element, replicating that element will cause all line items to be updated to the same value. For example, replicating an account number in a line item will cause all line items to have that same account number.
