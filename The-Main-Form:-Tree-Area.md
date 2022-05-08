### The Tree Area
When an eConnect transaction has been selected, the contents of the eConnect transaction will be displayed in the Tree Area. Each taXXX eConnect node will be listed. These eConnect nodes can be expanded and their eConnect elements will be displayed.

Here are three examples. On the left is a GLTransactionType, which is composed of six eConnect nodes. All of the nodes are closed and none have been checked. Checked nodes will be discussed further below.

In the center is the same GLTransactionType, but the Header node has been expanded to show all of the eConnect elements. Note that the elements that are required by GP are highlighted in bold text and are checked. When starting with a clean slate, required elements are initially checked while the non-required elements are not. Any elements can be checked or unchecked as desired.

On the right is the same GLTransactionType, but this time the Line node has been expanded. This is a bit different from the Header node in that there is an extra level, with the taGLTransactionLineInsert node beneath the taGLTransactionLineInsert_Items node. This is because there can be more than one taGLTransactionLineInsert node in a transaction. All nodes that end with "\_items" can contain zero or more subnodes.

| GL Transaction - Closed | GL Transaction - Header Open | GL Transaction - Line Open | 
| ----------------------- | ---------------------------- | -------------------------- |
| ![GL Transaction - Closed](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Tree_Area_GL_Transaction_Closed.png) | ![GL Transaction - Header Open](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Tree_Area_GL_Transaction_taGLTransactionHeaderInsert_Open.png) | ![GL Transaction - Line Open](https://github.com/srw42/eConnect-Transaction-Explorer/blob/main/Tree_Area_GL_Transaction_taGLTransactionLineInsert_Items_Open.png) |
