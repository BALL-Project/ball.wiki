{{{#!comment
Note to Editors: Note, this page belongs to the ballaxy server, do not remove!
}}}
## Tutorial for BOA Constructor
1.Upload the example data.
 
 Click on _Shared Data_ in the top level bar, select _Data Libraries_. 
 
   [[Image(ballaxy_boa_1.png)]]

 A list with data libraries will be shown. Select _BOA Constructor Input Examples_ by clicking onto the name.

   [[Image(ballaxy_boa_2.png)]]
    
 The content of the library will be shown (6 files).
    
   [[Image(ballaxy_boa_3.png)]]

 Under that list actions for the selected dataset are provided. Select the *entire* dataset, then select the action _Import to current history_ (the default) and add all these files to your history by clicking on the _Go_ button.

   [[Image(ballaxy_boa_4.png)]]

 The upload is confirmed.

   [[Image(ballaxy_boa_5.png)]]

 Click on _Analyze Data_ in the top level menu, to return to the main page. 

 The _History_ on the right hand side now contains all six files: 3 molecular files in mol2 format and the corresponding structure diagram (SD) files. All bond orders in these files are set to one and need to be computed. :-)

   [[Image(ballaxy_boa_6.png)]]

1.Display the input in the browser.

 This step is not really necessary, but helps to understand the input data.
  
 Lets have a look on the example file _5: BOA_nontrivial_example_1_ in the history. Click on the name, and more information to the file like its format (mol2) is provided.  

    [[Image(ballaxy_boa_7.png)]]

 To display the file in the browser click on the eye icon at the right of the file name.

 The paragraph “@<TRIPOS>BOND” stores the bond orders and in this case all bond orders are set to one. 

    [[Image(ballaxy_boa_8.png)]]

 If you prefer an SD of the molecule, select in the history _3: Structure diagram for nontrivial input example 1_  and click on the eye icon to display the SD in the browser.
   
    [[Image(ballaxy_boa_9.png)]]

1.Apply the BOA Constructor workflow.

 If you are logged in, the input mask for BOA Constructor can be accessed via the menu _Workflow_ in the top level menu. A list will show all provided workflows (currently, only _BOA Constructor_). Click the arrow next to the workflow and then click _run_.

    [[Image(ballaxy_boa_10.png)]]

 If not, return to the main page by clicking on the ballaxy logo (upper left corner).    

 Click on the BOA Constructor label on the light green box.

    [[Image(ballaxy_boa_11.png)]]

 The BOA Constructor workflow is a combination of 3 tasks or tools: _MolecularFileConverter_, _BOAConstructor_ and the _StructureDiagramGenerator_.

    [[Image(ballaxy_boa_12.png)]]

 Select the file _5: BOA_nontrivial_example_1_ as input file for _Step 1: MolecularFileConverter_ and start the workflow with _Run workflow_.

    [[Image(ballaxy_boa_13.png)]]

 The workflow computes 9 additional files and adds them directly into your history (please note that due to caching reason, sometimes the browser initially only shows 5 results; reloading the page fixes this).

    [[Image(ballaxy_boa_14.png)]]

 File _7: MolecularFileConverter on data 5_ is the input file converted in to mol2 file format.

 File _8: BOA Constructor on data 7_, file _10: ..._ to _15: ..._ are the different bond order assignments in mol2 format, all equally possible.
    
 File _9: ..._ is an SD file for the first solution (file _8: ..._). 

 Click on the file named _8: BOA Constructor on data 7_ and display the file via the eye-tool (eye icon right besides the name).

    [[Image(ballaxy_boa_15.png)]]

 The paragraph “@<TRIPOS>BOND” contains the bond orders and we have single and double bond orders. To download the resulting file, click on the disc icon in the files history item.
     
    [[Image(ballaxy_boa_16.png)]]

 If you prefer a structure diagram for visualization, select file _9: Structure Diagram on data 8_  from the history and use the eye tool to have a look at the bond order assignment.

    [[Image(ballaxy_boa_17.png)]]


1.Create even more solutions.  

 Given an input file in mol2 format (as we have created in the previous example or can be done using the MolecularFileConverter tool), we can now create more or even sup-optimal bond order assignments if needed.
    
 Select the BOAConstructor tool from the tool bar on the left hand side.

    [[Image(ballaxy_boa_19.png)]]

 You can adapt 4 parameters:
    
       *the input mol2-file*: select _5: BOA_nontrivial_example_1_ 
    
       *maximal number of assignment solutions*: upper bound of 10 is reasonable
    
       *compute sub-optimal assignments as well*: this is interesting, we try true (click on the box and a tip appears)

       *penalty score rules*: we try the default _BALL_ 


 This run will produce 10 solutions.
