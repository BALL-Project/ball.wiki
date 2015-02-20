{{{#!comment
Note to Editors: Note, this page belongs to the ballaxy server, do not remove!
}}}

# Frequently asked questions about ballaxy

* *What is the aim of ballaxy?*
     ballaxy offers tools and workflows aiming at tasks in the field of computer aided drug design that are 
     computationally very demanding and typically generate large numbers of structures in a defined and 
     parameterized sequence of steps. 
     ballaxy offers a well defined interface for complex software to a large number of users, e.g. a research group and collaborators.

     It is based on the popular Galaxy system.

* *Where can I find ballaxy?*

     We offer ballaxy via https://ballaxy.bioinf.uni-sb.de/ 

* *How to register for ballaxy web server?*
     Click on the _User menu_ of the top menu bar.

     [[Image(ballaxy_login_short.png)]]

* *Are there Tutorials?*
     Our collection of tutorials is listed [here](ballaxy#point_tutorials). 

* *What is the difference between workflow and tool?*
       A *_tool*_ is a single task program and can be found on the left hand side bar. 
       We currently offer four types of tools: "BALL/BOA Constructor", "BALL/NMR", "GetData", and "!Graph/Display Data".

       A *_workflow*_ is a predefined sequence of tools. The BOAConstructor workflow , e.g., allows any valid input file, converts it via the “MolecularFileConverter” into mol2 format, applies the “BOAConstructor” tool to compute a bond order assignment which is returned in mol2 file format, and finally computes an SD file for that bond order assignment using the “Structure Diagram of a molecule” tool.

       For more information on workflows and tools, please see the documentation of the galaxy workflow system which was customized to build ballaxy (http://wiki.g2.bx.psu.edu/FrontPage).

* *How can I download/share workflows?*
    The published workflows can be accessed via the menu _Shared Data_ -> _Published Workflows_ in the top level menu. 
     
    Detailed instructions are given [here](ballaxy/NightShift_Tutorial#point_import_workflow).
    
* *How long are the results stored?*
       The framework offers a full history of input and output data. If you use a login, your history is stored on the server 
       (at least as long as there is hardware space available). 
       Otherwise the history will be deleted after leaving the webpage.

* *How to upload data?*
      A file (molecular or other) can be uploaded via the “Upload File" - tool which you can find in the “Get Data” tool box on the left hand side. A file can be either copied and pasted into the URL/Text - box in ballaxy's "Get Data => Upload File" - tool, or uploaded. It is then entered into the users framework history (seen on the right hand side).

* *How can I download a file?*
    Select your file of choice in the history by clicking on its name. Then a disc icon appears, click on that icon to start the download.

* *How to contribute tools to ballaxy?*
    Please contact the BALL developer team via our [user list](https://groups.google.com/forum/?fromgroups#!forum/ball-user-list)  or  [developer list](https://groups.google.com/forum/?fromgroups#!forum/ball-developer-list).   

* *How can I get the source code?*
    Please find information on how to access our source code [here](ballaxy#point_download). 

* *How can I set up my own instance of ballaxy?*
    Please find instructions on how to set up your own ballaxy instance [[Ballaxy_Setup|here]]. 

* *How to cite ballaxy?*
    Information on what and how to cite ballaxy can be found [here](ballaxy/HowToCite).