When an eConnect transaction has been selected, the structure of the eConnect transaction will be displayed in the Tree. Each taXXX eConnect node will be listed. These eConnect nodes can be expanded and their eConnect elements will be displayed.

Below are three examples.

On the left is a GLTransactionType, which is composed of six eConnect nodes. All of the nodes are closed and none have been checked.

In the center is the same GLTransactionType, but the Header node has been expanded to show all of the eConnect elements. Note that the elements that are required by GP are highlighted in bold text and are checked. When a transaction is initially selected, required elements are checked while the non-required elements are not. Any elements can be checked or unchecked as desired.

On the right is the same GLTransactionType, but this time the Line node has been expanded. This is a bit different from the Header node in that there is an extra level, with the taGLTransactionLineInsert node beneath the taGLTransactionLineInsert_Items node. This is because there can be more than one taGLTransactionLineInsert node in a transaction. All nodes that end with "\_items" can contain zero or more subnodes.

| GL Transaction - Closed | GL Transaction - Header Expanded| GL Transaction - Line Item Expanded| 
| ----------------------- | ---------------------------- | -------------------------- |
| ![GL Transaction - Closed](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Tree_Area_GL_Transaction_Closed.png) | ![GL Transaction - Header Open](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Tree_Area_GL_Transaction_taGLTransactionHeaderInsert_Open.png) | ![GL Transaction - Line Open](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Tree_Area_GL_Transaction_taGLTransactionLineInsert_Items_Open.png) |

## Selecting/Deselecting Multiple Nodes
Right-clicking on an eConnect element will display a context menu with three options:

![Tree Context Menu](https://github.com/Steve-Wootton/eConnect-Transaction-Explorer/blob/main/screenshots/Main_Form_Tree_ContextMenu.png?raw=true "Tree Context Menu")

### Select All Elements
Selecting this menu entry will cause all elements at the current level of the tree to be selected. All elements will be displayed in the Editor.
### Deselect All Elements
Selecting this menu entry will cause all elements at the current level of the tree to be deselected. No elements will be displayed in the Editor.
### Select Only Required Elements
Selecting this menu entry will cause only the required elements at the current level of the tree to be selected. All non-required elements will be deselected. Only the required elements will be displayed in the Editor.