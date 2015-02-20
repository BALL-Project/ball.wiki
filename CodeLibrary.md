# Code Library

Welcome to the _Code Library_. Here you can find useful code snippets for the direct use in your programs.
If you want to post code yourself, great! Just read [#HowtoPost how to post] and paste your code!

## Programming in C++

If you do not use the [CMake buildsystem](UsingCMakeExternally) to make your own written BALL code, here you find an exemplary makefile:

 * [A simple BALL Makefile](CodeLibrary/Makefile)
 * [Disable BALL Warnings and Errors](CodeLibrary/DisableWarnings)

### Input / Output

 * [Opening and writing any molecular file format known by BALL](CodeLibrary/MolFileFactory) ([C++](CodeLibrary/MolFileFactory#C) , [Python](CodeLibrary/MolFileFactory#Python))
 * [Load a PDBFile into a Protein](CodeLibrary/LoadPDBFileIntoProtein) ([C++](CodeLibrary/LoadPDBFileIntoProtein#C) , [Python](CodeLibrary/LoadPDBFileIntoProtein#python))
 * [Load a ligand file into a System](CodeLibrary/LoadLigandFileIntoSystem) ([C++](CodeLibrary/LoadLigandFileIntoSystem#C) , [Python](CodeLibrary/LoadLigandFileIntoSystem#python))
 * [Write a system into a PDBFile](CodeLibrary/WriteAPDBFile) ([C++](CodeLibrary/WriteAPDBFile#C) , [Python](CodeLibrary/WriteAPDBFile#python))
 * [Load a DCDFile into a Protein](CodeLibrary/LoadDCDFileIntoProtein) ([C++](CodeLibrary/LoadDCDFileIntoProtein#C))
 * [Write a protein into a DCDFile](CodeLibrary/WriteDCDFile) ([C++](CodeLibrary/WriteDCDFile#C)))
 * [Convert molecular files between different formats](CodeLibrary/ConvertFileFormats) ([C++](CodeLibrary/ConvertFileFormats#C), [Python](CodeLibrary/ConvertFileFormats#python))


### Iterate over atoms, bonds, residues, chains, molecules, ...

 * [Iterate over all Chains in a System](CodeLibrary/IterateOverAllChainsInASystem) ([C++](CodeLibrary/IterateOverAllChainsInASystem#C) , [Python](CodeLibrary/IterateOverAllChainsInASystem#python))
 * [Iterate over all Residues of a System](CodeLibrary/IterateOverAllResiduesOfASystem) ([C++](CodeLibrary/IterateOverAllResiduesOfASystem#C) , [Python](CodeLibrary/IterateOverAllResiduesOfASystem#python))
 * [Iterate over Atoms specified by SMARTS expression(s)](CodeLibrary/IterateOverSMARTSSpecifiedAtomsInASystem) ([C++](CodeLibrary/IterateOverSMARTSSpecifiedAtomsInASystem#C) , [Python](CodeLibrary/IterateOverSMARTSSpecifiedAtomsInASystem#python))
 * [Iterate over all Proteins of a System](CodeLibrary/IterateOverAllProteinsOfASystem) ([C++](CodeLibrary/IterateOverAllProteinsOfASystem#C) , [Python](CodeLibrary/IterateOverAllProteinsOfASystem#python))
 * [Iterate over all Chains of a Protein](CodeLibrary/IterateOverAllChainsOfAProtein) ([C++](CodeLibrary/IterateOverAllChainsOfAProtein#C) , [Python](CodeLibrary/IterateOverAllChainsOfAProtein#python))
 * [Iterate over all Residues of a Chain](CodeLibrary/IterateOverAllResiduesOfAChain) ([C++](CodeLibrary/IterateOverAllResiduesOfAChain#C) , [Python](CodeLibrary/IterateOverAllResiduesOfAChain#python))
 * [Iterate over all Atoms of a Residue](CodeLibrary/IterateOverAllAtomsOfAResidue) ([C++](CodeLibrary/IterateOverAllAtomsOfAResidue#C) , [Python](CodeLibrary/IterateOverAllAtomsOfAResidue#python))
 * [Iterate over all Atoms of a Molecule](CodeLibrary/IterateOverAllAtomsOfAMolecule) ([C++](CodeLibrary/IterateOverAllAtomsOfAMolecule#C) , [Python](CodeLibrary/IterateOverAllAtomsOfAMolecule#python))
 * [Iterate over all Bonds of an Atom](CodeLibrary/IterateOverAllBondsOfAnAtom) ([C++](CodeLibrary/IterateOverAllBondsOfAnAtom#C) , [Python](CodeLibrary/IterateOverAllBondsOfAnAtom#python))
 * [Iterate over all Atoms in an AtomContainer](CodeLibrary/IterateOverAllAtomsOfAMolecule) ([C++](CodeLibrary/IterateOverAllAtomsOfAMolecule#C) , [Python](CodeLibrary/IterateOverAllAtomsOfAMolecule#python))
 * [Iterate over all Atom pairs in an AtomContainer](CodeLibrary/IterateOverAllAtomPairsInAnAtomContainer)
 * [Iterate over all Bonds in an AtomContainer](CodeLibrary/IterateOverAllBondsInAnAtomContainer)

### Handling Molecules

 * [Create a simple Molecule](CodeLibrary/CreateASimpleMolecule) ([C++](CodeLibrary/CreateASimpleMolecule#C) , [Python](CodeLibrary/CreateASimpleMolecule#python))
 * [Determining the element type of an Atom](CodeLibrary/DetermineElementType)
 * [Create a peptide from its amino acid sequence](CodeLibrary/CreateAPeptide) ([C++](CodeLibrary/CreateAPeptide#C) , [Python](CodeLibrary/CreateAPeptide#python))
 * [Copy a Molecule](CodeLibrary/CopyAMolecule)
 * [Determining the Protein's amino acid sequence in one/three-letter-code](CodeLibrary/DetermineResidueSequence)  ([C++](CodeLibrary/DetermineResidueSequence#C) , [Python](CodeLibrary/DetermineResidueSequence#python))
 * [Get the one letter code amino acid sequence out of a .pdb file](CodeLibrary/1LetterCode)
 * [Identify atoms during a complex algorithm](CodeLibrary/IdentifyAtoms)
 * [Get a single chain out of a system](CodeLibrary/GetChain)
 * [Get backbone atoms of a protein](CodeLibrary/GetBackboneAtoms)([C++](CodeLibrary/GetBackboneAtoms#C) , [Python](CodeLibrary/GetBackboneAtoms#python))
 * [Map two Molecules](CodeLibrary/RMSD)([wiki:CodeLibrary/Mapping2Proteins])

 * [Remove water in a System](CodeLibrary/RemoveWaterInSystem)([C++](CodeLibrary/RemoveWaterInSystem#C) , [Python](CodeLibrary/RemoveWaterInSystem#python))
 * [Computing angles in BALL](CodeLibrary/ComputeAngle) ([C++](CodeLibrary/ComputeAngle#C) , [Python](CodeLibrary/ComputeAngle#python))
 * [Translate an entire Molecule](CodeLibrary/TranslateAMolecule)
 * [Locate atoms in a spatial proximity (HashGrid)](CodeLibrary/LocateAtomsInSpatialProximity) ([C++](CodeLibrary/LocateAtomsInSpatialProximity#C) , [Python](CodeLibrary/LocateAtomsInSpatialProximity#python))
{{{
#!comment
* [Compute bond orders of a ligand](CodeLibrary/ComputeBondOrders)([C++](CodeLibrary/ComputeBondOrders#C) , [Python](CodeLibrary/ComputeBondOrders#python))
}}}
 
 * [Compute Hydrogen bonds of a molecule](CodeLibrary/ComputeHydrogenBondsOfMolecule_old)
 * [Compute Secondary Structures of a molecule](CodeLibrary/ComputeSecondaryStruture)
 * [Aromatize a molecule's bonds](CodeLibrary/AromatizeMolecule_old)
 * [Check whether a bond is aromatic without actually setting aromaticity](CodeLibrary/CheckIfAromaticWithoutAssigningAromaticity)
 * [Change the rotamer of a residue](CodeLibrary/Rotamer)
 * [Add caps to a peptide](CodeLibrary/PeptideCaps)
 * [Mutate amino acids of a protein or peptide](CodeLibrary/ProteinMutation)
 * [Translate a functional group](CodeLibrary/TranslateFunctionalGroup)

 * [Compute the Surface (Solvent Accessible Surface - SAS) areas of atoms](CodeLibrary/ComputeSAS) ([C++](CodeLibrary/ComputeSAS#C) , [Python](CodeLibrary/ComputeSAS#Python))
 * [Assign radii](CodeLibrary/AssignRadii) ([C++](CodeLibrary/AssignRadii#C) , [Python](CodeLibrary/AssignRadii#Python))

 * [Add missing hydrogens to a protein](CodeLibrary/AddHydrogensToProtein)
 * [Add missing hydrogens to a ligand](CodeLibrary/AddHydrogensToLigand) ([C++](CodeLibrary/AddHydrogensToLigand#C) , [Python](CodeLibrary/AddHydrogensToLigand#Python))
 * [Energetically minimize a protein's conformation](CodeLibrary/MinimizeAProtein)
 * [Compute Amber Energy of a system](CodeLibrary/AmberEnergyEvaluations)
 * [Map two structures onto each other and calculate their RMSD](CodeLibrary/RMSD) ([C++](CodeLibrary/RMSD#C) , [Python](CodeLibrary/RMSD#Python))

 * [Physical constants in BALL](CodeLibrary/BALLsPhysicalConstants) ([C++](CodeLibrary/BALLsPhysicalConstants#C) , [Python](CodeLibrary/BALLsPhysicalConstants#python))
 * [Store user defined properties of atoms](CodeLibrary/StoreUserDefinedProperties) ([C++](CodeLibrary/StoreUserDefinedProperties#C) , [Python](CodeLibrary/StoreUserDefinedProperties#python))
 * [Create temporary files](CodeLibrary/CreateTemporaryFiles) ([C++](CodeLibrary/CreateTemporaryFiles#C) , [Python](CodeLibrary/CreateTemporaryFiles#Python))

### New version (1.4.0)

* [Assign chemical shifts from an NMRStar file](CodeLibrary/NMRFile)
* [Aromatize a Molecule's bonds](CodeLibrary/AromatizeMolecule)
* [Convert atom names between naming schemata](CodeLibrary/ConvertAtomNames)
* [Convert hydrogens from PDB to BMRB naming scheme](CodeLibrary/ConvertAtomNames)
* [Compute Hydrogen bonds of a Molecule](CodeLibrary/ComputeHydrogenBondsOfMolecule) ([C++](CodeLibrary/ComputeHydrogenBondsOfMolecule#C) , [Python](CodeLibrary/ComputeHydrogenBondsOfMolecule#python))
* [Kekulize a Molecule's bond orders](CodeLibrary/KekulizeMolecule)

### Version (1.4.1)
 * [Compute bond orders of a ligand](CodeLibrary/ComputeBondOrders) ([C++](CodeLibrary/ComputeBondOrders#C) , [Python](CodeLibrary/ComputeBondOrders#python))


### Upcomming version (1.4.2)

## Scripting with python

  An introduction to our python interface can be found [here](BALLPythonScripting).

### via BALLView

 * [Visualize the results of your python script in BALLView](CodeLibrary/Python_UpdateBALLViewSceneWithPython)
 * [Identify neighboring residues in BALLView given a selection](CodeLibrary/Python_IdentifyNeighborResidues)
 * [Minimize the RMSD of two systems](CodeLibrary/Python_MinimizeRMSD) 
 * [Remove Water](CodeLibrary/Python_RemoveWater)
 * [Add missing hydrogens to a system and optimize their positions](CodeLibrary/Python_AddHydrogensToProtein)
 * [Create simple geometric objects in BALLView](CodeLibrary/Python_CreateGeometricObjects)
 * [Setup an explicit solvent molecular dynamics (MD) simulation](CodeLibrary/Python_MDSetup)


### via pure BALL python

All function and type definitions needed to use the BALL API are included in your code by the following line:
``` python
#!python
import BALL
```
or
``` python
#!python
from BALL import *
```
 

## How to Post

If you have code snippets, that should be useful for others, post them here. 

*Please make sure that your code compiles prior to posting! *

You can get syntax highlighting by enclosing your code in ticks ``` ` ``` in markdown followed by the language (either cpp or python)

For further information on how to post, just look at some examples found on this page.