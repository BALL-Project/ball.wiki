{{{#!comment
Note to Editors: Note, this page belongs to the ballaxy server, do not remove!
}}}

# Frequently asked questions about NightShift

For general questions on how to use ballaxy, see [here](ballaxy_Help).

* *What is the aim of NightShift?*
	Given the current state of PDB and BMRB, up-to-date _protein_ chemical shift prediction models can be trained and applied. 
        
        The user can select predictors from a pre-defined feature set to train a random forest model. 
        
        This also allows evaluation of features. 
        
        In contrast to other approaches, we focus on NMR resolved PDB structures, assuming that both data sets originate from the very same experiment.  

* *What does NightShift stands for?*
     _NMR shift Inference by General Hybrid model Training_ for data set generation and training of hybrid NMR chemical shift prediction methods
          

* *Which features are provided?*
  NightShift offers a number of pre-implemented features on atom residue or chain level    
   * *_semi classical*_ contributions like ring current (Haigh1972), electric field effect (Buckingham1960), hydrogen bonding (Neal2003), random coil (Wishart1995)
   * *_sequence*_ based features like amino acid type, alignment score, sequence length, …
   * *_structure*_ based descriptors like psi, phi and chi angles, surface contributions, rotamer states, atomic density, disulfid bonds, hydrogen bonds,..
   * and *_force field*_ based features like Amber energies and Amber atom types 

* *What does the tool _DownloadNMRPredict_ do exactly?*
     The workflow operates on a backend data base with the current content of corresponding PDB and BMRB files taken from 
     http://www.bmrb.wisc.edu/ftp/pub/bmrb/nmr_pdb_integrated_data/adit_nmr_matched_pdb_bmrb_entry_ids.csv.
     
     If a user runs the tool, new data is automatically added to this data base.
  
     The output of that tool is a complete mapping list, which can be restricted, e.g. due to homology, with the _RestrictPDB2BMRBMapping_ tool. 

* *How can the model be applied?*
     The created prediction model can be applied to a pdb file via the tool _PredictNMRShifts_. 
     
     The input parameters are the pdb file, the current chain (default is 'A') and the feature specification file that was used to create the model.  
     
     The result is a comma separated file with chemical shift values.


* *Is there a predefined model?*
     Using our workflow NightShift we trained and evaluated a protein chemical shift prediction model, which we call _Spinster_ (_Single ProteIn NMR Shift deTERmination_) .
     
     The Spinster model is offered via the _Spinster_ tool.
 

* *How are training and test set determined?*
     The training percentage is a user editable parameter of the _TrainNMRShiftModel_ tool. Atoms are assigned randomly to test or training set.


* *How can other traininig and test sets be used?*
     Due to the limited space and capacity on our server, we currently support only the official PDB-to-BMRB mapping.

     For further scenarios we offer the source code via our [ bitbucket repository](https://bitbucket.org/akdehof/ballaxy-tools/overview).


* *Is there an off-line version?*
     Yes, the source code of our tools and scripts can be downloaded from our [bitbucket repository](https://bitbucket.org/akdehof/ballaxy-tools/overview).

     As described in the NMR/readme.txt file, successful installation requires: 
     
          BALL 1.4.1 or later [[br]]
          ballaxy tools source code [ bitbucket repository](https://bitbucket.org/akdehof/ballaxy-tools/overview) [[br]]
          ClustalW [[br]]
          sqlite3 [[br]]
          python [[br]]
          R with packages:
              RSQLite [[br]]
              outliers [[br]]
              foreach [[br]]
              MASS [[br]]
              randomForest [[br]]
              e1071 [[br]]
 