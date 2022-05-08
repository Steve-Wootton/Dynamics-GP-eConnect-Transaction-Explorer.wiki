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
