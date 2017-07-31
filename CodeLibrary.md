# Code Library

Welcome to the _Code Library_. Here you can find useful C++ and Python code snippets for the BALL and VIEW libraries as well as the BALLView application. An introduction to our Python interface can be found [here](BALLPythonScripting).

Feel free to add your own code to this page (please make sure to read [how to post](#HowtoPost) first)!

## BALL library

### Input / Output

 * [Opening and writing any molecular file format known by BALL](MolFileFactory) ([C++](MolFileFactory#C) , [Python](MolFileFactory#Python))
 * [Load a PDBFile into a Protein](LoadPDBFileIntoProtein) ([C++](LoadPDBFileIntoProtein#C) , [Python](LoadPDBFileIntoProtein#python))
 * [Write a system into a PDBFile](WriteAPDBFile) ([C++](WriteAPDBFile#C) , [Python](WriteAPDBFile#python))
 * [Load a DCDFile into a Protein](LoadDCDFileIntoProtein) ([C++](LoadDCDFileIntoProtein#C))
 * [Write a protein into a DCDFile](WriteDCDFile) ([C++](WriteDCDFile#C))
 * [Convert molecular files between different formats](ConvertFileFormats) ([C++](ConvertFileFormats#C), [Python](ConvertFileFormats#python))


### Iterating

 * [Iterate over all Chains in a System](IterateOverAllChainsInASystem) ([C++](IterateOverAllChainsInASystem#C) , [Python](IterateOverAllChainsInASystem#python))
 * [Iterate over all Residues of a System](IterateOverAllResiduesOfASystem) ([C++](IterateOverAllResiduesOfASystem#C) , [Python](IterateOverAllResiduesOfASystem#python))
 * [Iterate over Atoms specified by SMARTS expression(s)](IterateOverSMARTSSpecifiedAtomsInASystem) ([C++](IterateOverSMARTSSpecifiedAtomsInASystem#C) , [Python](IterateOverSMARTSSpecifiedAtomsInASystem#python))
 * [Iterate over all Proteins of a System](IterateOverAllProteinsOfASystem) ([C++](IterateOverAllProteinsOfASystem#C) , [Python](IterateOverAllProteinsOfASystem#python))
 * [Iterate over all Chains of a Protein](IterateOverAllChainsOfAProtein) ([C++](IterateOverAllChainsOfAProtein#C) , [Python](IterateOverAllChainsOfAProtein#python))
 * [Iterate over all Residues of a Chain](IterateOverAllResiduesOfAChain) ([C++](IterateOverAllResiduesOfAChain#C) , [Python](IterateOverAllResiduesOfAChain#python))
 * [Iterate over all Atoms of a Residue](IterateOverAllAtomsOfAResidue) ([C++](IterateOverAllAtomsOfAResidue#C) , [Python](IterateOverAllAtomsOfAResidue#python))
 * [Iterate over all Atoms of a Molecule](IterateOverAllAtomsOfAMolecule) ([C++](IterateOverAllAtomsOfAMolecule#C) , [Python](IterateOverAllAtomsOfAMolecule#python))
 * [Iterate over all Bonds of an Atom](IterateOverAllBondsOfAnAtom) ([C++](IterateOverAllBondsOfAnAtom#C) , [Python](IterateOverAllBondsOfAnAtom#python))
 * [Iterate over all Atoms in an AtomContainer](IterateOverAllAtomsOfAMolecule) ([C++](IterateOverAllAtomsOfAMolecule#C) , [Python](IterateOverAllAtomsOfAMolecule#python))
 * [Iterate over all Atom pairs in an AtomContainer (C++)](IterateOverAllAtomPairsInAnAtomContainer)
 * [Iterate over all Bonds in an AtomContainer (C++)](IterateOverAllBondsInAnAtomContainer)

### Handling Molecules

 * [Create a simple Molecule](CreateASimpleMolecule) ([C++](CreateASimpleMolecule#C) , [Python](CreateASimpleMolecule#python))
 * [Determining the element type of an Atom (C++)](DetermineElementType)
 * [Create a peptide from its amino acid sequence](CreateAPeptide) ([C++](CreateAPeptide#C) , [Python](CreateAPeptide#python))
 * [Determining the Protein's amino acid sequence in one/three-letter-code](DetermineResidueSequence)  ([C++](DetermineResidueSequence#C) , [Python](DetermineResidueSequence#python))
 * [Get the one letter code amino acid sequence out of a .pdb file (C++)](1LetterCode)
 * [Get a single chain out of a system (C++)](GetChain)
 * [Get backbone atoms of a protein](GetBackboneAtoms)([C++](GetBackboneAtoms#C) , [Python](GetBackboneAtoms#python))
 * [Map two Molecules (C++)](Mapping2Proteins)
 * [Remove water in a System](RemoveWaterInSystem)([C++](RemoveWaterInSystem#C) , [Python](RemoveWaterInSystem#python))
 * [Computing angles in BALL](ComputeAngle) ([C++](ComputeAngle#C) , [Python](ComputeAngle#python))
 * [Translate an entire Molecule (C++)](TranslateAMolecule)
 * [Locate atoms in a spatial proximity (HashGrid)](LocateAtomsInSpatialProximity) ([C++](LocateAtomsInSpatialProximity#C) , [Python](LocateAtomsInSpatialProximity#python))
 * [Compute Secondary Structures of a molecule (C++)](ComputeSecondaryStruture)
 * [Check whether a bond is aromatic without actually setting aromaticity (C++)](CheckIfAromaticWithoutAssigningAromaticity)
 * [Change the rotamer of a residue (C++)](Rotamer)
 * [Add caps to a peptide (C++)](PeptideCaps)
 * [Mutate amino acids of a protein or peptide (C++)](ProteinMutation)
 * [Translate a functional group (C++)](TranslateFunctionalGroup)
 * [Compute the Surface (Solvent Accessible Surface - SAS) areas of atoms](ComputeSAS) ([C++](ComputeSAS#C) , [Python](ComputeSAS#Python))
 * [Assign radii](AssignRadii) ([C++](AssignRadii#C) , [Python](AssignRadii#Python))
 * [Compute Hydrogen bonds of a molecule (C++)](ComputeHydrogenBondsOfMolecule_old)
 * [Add missing hydrogens to a protein (C++)](AddHydrogensToProtein)
 * [Add missing hydrogens to a ligand](AddHydrogensToLigand) ([C++](AddHydrogensToLigand#C) , [Python](AddHydrogensToLigand#Python))
 * [Energetically minimize a protein's conformation (C++)](MinimizeAProtein)
 * [Compute Amber Energy of a system (C++)](AmberEnergyEvaluations)
 * [Map two structures onto each other and calculate their RMSD](RMSD) ([C++](RMSD#C) , [Python](RMSD#Python))
 * [Physical constants in BALL](BALLsPhysicalConstants) ([C++](BALLsPhysicalConstants#C) , [Python](BALLsPhysicalConstants#python))
 * [Store user defined properties of atoms](StoreUserDefinedProperties) ([C++](StoreUserDefinedProperties#C) , [Python](StoreUserDefinedProperties#python))
 * [Create temporary files](CreateTemporaryFiles) ([C++](CreateTemporaryFiles#C) , [Python](CreateTemporaryFiles#Python))
* [Aromatize a Molecule's bonds (C++)](AromatizeMolecule)
* [Compute Hydrogen bonds of a Molecule](ComputeHydrogenBondsOfMolecule) ([C++](ComputeHydrogenBondsOfMolecule#C) , [Python](ComputeHydrogenBondsOfMolecule#python))
* [Kekulize a Molecule's bond orders (C++)](KekulizeMolecule)
* [Convert atom names between naming schemata (C++)](ConvertAtomNames)
* [Convert hydrogens from PDB to BMRB naming scheme (C++)](ConvertAtomNames)
 * [Compute bond orders of a ligand](ComputeBondOrders) ([C++](ComputeBondOrders#C) , [Python](ComputeBondOrders#python))

### Misc
* [Disable BALL Warnings and Errors (C++)](DisableWarnings)

## VIEW library
 * [Create a minimal GUI (C++)](UsingVIEW)

## BALLView application
You can run Python code from within the BALLView application through the Python widget (until version 1.4) or the Jupyter plugin (since version 1.5).
 * [Visualize the results of your script (Python)](Python_UpdateBALLViewSceneWithPython)
 * [Identify neighboring residues for a given selection (Python)](Python_IdentifyNeighborResidues)
 * [Minimize the RMSD of two systems (Python)](Python_MinimizeRMSD) 
 * [Remove Water (Python)](Python_RemoveWater)
 * [Add missing hydrogen atoms to a system and optimize their positions (Python)](Python_AddHydrogensToProtein)
 * [Create simple geometric objects (Python)](Python_CreateGeometricObjects)
 * [Setup an explicit solvent molecular dynamics (MD) simulation (Python)](Python_MDSetup)

## How to post

If you have code snippets that could be useful to other users, feel free to post them here. 

*Please make sure that your code compiles prior to posting!*

You can get syntax highlighting by enclosing your code in ticks ``` ` ``` in markdown followed by the language (either `cpp` or `python`)

For further information on how to post, just look at some examples found on this page.