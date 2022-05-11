# eConnect Transaction Explorer
The eConnect Transaction Explorer is a graphical front end application for Microsoft Dynamics GP eConnect.

## Overview
Microsoft Dynamics Great Plains, or simply *GP*, has an API that is referred to as *eConnect*. eConnect is based on XML-formatted messages and is primarily used to move data into GP. It provides similar functionality to what is available through the standard GP user interface, with some exceptions.

The eConnect Transaction Explorer is an application that allows the user to easily explore all of the available eConnect transactions, select transactions to execute and populate transaction data, and to test/execute transactions against GP, all in a convenient graphical interface. For example, here is a screenshot of a sample GL transaction with two distributions that has been tested successfully against a running instance of GP:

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

Please see the Installation section for instructions on how to install the eConnect Transaction Explorer.