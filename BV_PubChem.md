## Download molecules directly from Pub Chem

BALLView provides direct download of molecular structures deposited in the Pub Chem database. The dialog can be found in the main menu

{{{
File -> Open -> PubChem
}}}

Enter *coffein* in the _PubChem_ line edit and press the _PubChem_ button.

The _Results_ window will fill up with all entries matching your query. Double click onto a result and a structure sketch and a detailed description are provided.

Pressing the _Add_ button will create the highlighted result and add it as a system to BALLView's _Structure_ window. 

In most cases the Pub Chem database offers molecules _without_ any hydrogens, thus H-atoms have to be added.

For non proteins, this task is performed by the _Saturate Hydrogens_ method
{{{
Tools -> saturateHydrogens
}}}
This method assumes the bond orders to be are correct and adds hydrogens (if missing) according to free valences.

Finally, we have to optimize all atom positions. This task can be performed by BALLView's _Quick Optimizer_. 
Highlight the system who's atom positions you want to optimize and press the _Quickly optimize_ button.



