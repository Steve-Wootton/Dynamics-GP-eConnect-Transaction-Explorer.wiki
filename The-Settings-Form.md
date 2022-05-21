The Settings form allows for the configuration of two database connection strings, the path to the application's configuration files, and settings that allow the colors of the eConnect XML display.

# Database Connection Strings
1. The application needs two database connection strings to be defined, one for the DYNAMICS database and a second for the desired company database. The DYNAMICS connection string is displayed first with the company connection string beneath.

   ![Settings Form With Connection Strings Highlighted](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Settings_Form_With_Connection_Strings_Highlighed.png?raw=true "Settings Form With Connection Strings Highlighted")  

   If you know the database connection strings for the DYNAMICS and the GP company databases, you can enter them directly into the corresponding fields. Alternatively, you can use the Data Link Properties form to build them for you. To do this, click on the Data Link Property buttons to the right of the connection string fields:
   
   ![Data Link Property Buttons Highlighted](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Settings_Form_With_Connection_String_Builder_Buttons_Highlighed.png "Data Link Property Buttons Highlighted")  
   
   ## Data Link Properties Form
   The Data Link Properties form allows you to interactively build database connection strings.
      * **Provider Tab** 
      
         Click on the Provider tab and select the appropriate database connection provider. In this example, the Microsoft OLE DB Provider for SQL Server has been chosen.

         ![Provider Tab](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Data_Link_Properties_Form_Provider_Tab.png "Provider Tab")

         Click on the Next button to move to the Connection tab.
      * **Connection Tab** 
      
         In the Connection tab, select the database server, enter the database credentials, and select the desired database.
 
         ![Connection Tab](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Data_Link_Properties_Form_Connection_Tab.png "Connection Tab")

   Click on the OK button to return to the Settings form. The database connection field will now be populated. Repeat with the other database connection field.
   
   ![Settings Form With Color Buttons Highlighted](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Settings_Form_With_Color_Buttons_Highlighed.png "Settings Form With Color Buttons Highlighted")

Note - the status strip at the bottom-left of the Main form should show the database names that you have configured above:

   ![Status Strip with Database Names](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Status_Strip_With_Database_Names.png?raw=true "Status Strip with Database Names") 
# Path to the Configuration Files
The eConnect Transaction Explorer installs several configuration files that are automatically placed in a subfolder beneath the main application folder. This configuration setting is provided in case there is a need to move these files somewhere else.

   ![Settings Form With Configuration Folder Highlighted](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Settings_Form_With_Config_Files_Folder_Highlighted.png "Settings Form With Configuration Folder Highlighted")

# eConnect XML Display Colors
The eConnecct XML Display is part of the Main form and displays the eConnect XML that will be sent to GP. These settings allow the colors to be adjusted.

   ![Settings Form With Connection Strings Populated](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Settings_Form_With_Connection_Strings_Populated.png "Settings Form With Connection Strings Populated")