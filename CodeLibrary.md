# Code Library

Welcome to the _Code Library_. Here you can find useful code snippets for the direct use in your programs.
If you want to post code yourself, great! Just read [#HowtoPost how to post] and paste your code!

## Programming in C++

If you do not use the [CMake buildsystem](UsingCMakeExternally) to make your own written BALL code, here you find an exemplary makefile:

 * [A simple BALL Makefile](Makefile)
 * [Disable BALL Warnings and Errors](DisableWarnings)

### Input / Output

 * [Opening and writing any molecular file format known by BALL](MolFileFactory) ([C++](MolFileFactory#C) , [Python](MolFileFactory#Python))
 * [Load a PDBFile into a Protein](LoadPDBFileIntoProtein) ([C++](LoadPDBFileIntoProtein#C) , [Python](LoadPDBFileIntoProtein#python))
 * [Load a ligand file into a System](LoadLigandFileIntoSystem) ([C++](LoadLigandFileIntoSystem#C) , [Python](LoadLigandFileIntoSystem#python))
 * [Write a system into a PDBFile](WriteAPDBFile) ([C++](WriteAPDBFile#C) , [Python](WriteAPDBFile#python))
 * [Load a DCDFile into a Protein](LoadDCDFileIntoProtein) ([C++](LoadDCDFileIntoProtein#C))
 * [Write a protein into a DCDFile](WriteDCDFile) ([C++](WriteDCDFile#C)))
 * [Convert molecular files between different formats](ConvertFileFormats) ([C++](ConvertFileFormats#C), [Python](ConvertFileFormats#python))


### Iterate over atoms, bonds, residues, chains, molecules, ...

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
 * [Iterate over all Atom pairs in an AtomContainer](IterateOverAllAtomPairsInAnAtomContainer)
 * [Iterate over all Bonds in an AtomContainer](IterateOverAllBondsInAnAtomContainer)

### Handling Molecules

 * [Create a simple Molecule](CreateASimpleMolecule) ([C++](CreateASimpleMolecule#C) , [Python](CreateASimpleMolecule#python))
 * [Determining the element type of an Atom](DetermineElementType)
 * [Create a peptide from its amino acid sequence](CreateAPeptide) ([C++](CreateAPeptide#C) , [Python](CreateAPeptide#python))
 * [Copy a Molecule](CopyAMolecule)
 * [Determining the Protein's amino acid sequence in one/three-letter-code](DetermineResidueSequence)  ([C++](DetermineResidueSequence#C) , [Python](DetermineResidueSequence#python))
 * [Get the one letter code amino acid sequence out of a .pdb file](1LetterCode)
 * [Identify atoms during a complex algorithm](IdentifyAtoms)
 * [Get a single chain out of a system](GetChain)
 * [Get backbone atoms of a protein](GetBackboneAtoms)([C++](GetBackboneAtoms#C) , [Python](GetBackboneAtoms#python))
 * [Map two Molecules](Mapping2Proteins)

 * [Remove water in a System](RemoveWaterInSystem)([C++](RemoveWaterInSystem#C) , [Python](RemoveWaterInSystem#python))
 * [Computing angles in BALL](ComputeAngle) ([C++](ComputeAngle#C) , [Python](ComputeAngle#python))
 * [Translate an entire Molecule](TranslateAMolecule)
 * [Locate atoms in a spatial proximity (HashGrid)](LocateAtomsInSpatialProximity) ([C++](LocateAtomsInSpatialProximity#C) , [Python](LocateAtomsInSpatialProximity#python))
{{{
#!comment
* [Compute bond orders of a ligand](ComputeBondOrders)([C++](ComputeBondOrders#C) , [Python](ComputeBondOrders#python))
}}}
 
 * [Compute Hydrogen bonds of a molecule](ComputeHydrogenBondsOfMolecule_old)
 * [Compute Secondary Structures of a molecule](ComputeSecondaryStruture)
 * [Aromatize a molecule's bonds](AromatizeMolecule_old)
 * [Check whether a bond is aromatic without actually setting aromaticity](CheckIfAromaticWithoutAssigningAromaticity)
 * [Change the rotamer of a residue](Rotamer)
 * [Add caps to a peptide](PeptideCaps)
 * [Mutate amino acids of a protein or peptide](ProteinMutation)
 * [Translate a functional group](TranslateFunctionalGroup)

 * [Compute the Surface (Solvent Accessible Surface - SAS) areas of atoms](ComputeSAS) ([C++](ComputeSAS#C) , [Python](ComputeSAS#Python))
 * [Assign radii](AssignRadii) ([C++](AssignRadii#C) , [Python](AssignRadii#Python))

 * [Add missing hydrogens to a protein](AddHydrogensToProtein)
 * [Add missing hydrogens to a ligand](AddHydrogensToLigand) ([C++](AddHydrogensToLigand#C) , [Python](AddHydrogensToLigand#Python))
 * [Energetically minimize a protein's conformation](MinimizeAProtein)
 * [Compute Amber Energy of a system](AmberEnergyEvaluations)
 * [Map two structures onto each other and calculate their RMSD](RMSD) ([C++](RMSD#C) , [Python](RMSD#Python))

 * [Physical constants in BALL](BALLsPhysicalConstants) ([C++](BALLsPhysicalConstants#C) , [Python](BALLsPhysicalConstants#python))
 * [Store user defined properties of atoms](StoreUserDefinedProperties) ([C++](StoreUserDefinedProperties#C) , [Python](StoreUserDefinedProperties#python))
 * [Create temporary files](CreateTemporaryFiles) ([C++](CreateTemporaryFiles#C) , [Python](CreateTemporaryFiles#Python))

### New version (1.4.0)

* [Assign chemical shifts from an NMRStar file](NMRFile)
* [Aromatize a Molecule's bonds](AromatizeMolecule)
* [Convert atom names between naming schemata](ConvertAtomNames)
* [Convert hydrogens from PDB to BMRB naming scheme](ConvertAtomNames)
* [Compute Hydrogen bonds of a Molecule](ComputeHydrogenBondsOfMolecule) ([C++](ComputeHydrogenBondsOfMolecule#C) , [Python](ComputeHydrogenBondsOfMolecule#python))
* [Kekulize a Molecule's bond orders](KekulizeMolecule)

### Version (1.4.1)
 * [Compute bond orders of a ligand](ComputeBondOrders) ([C++](ComputeBondOrders#C) , [Python](ComputeBondOrders#python))


### Upcomming version (1.4.2)

## Scripting with python

  An introduction to our python interface can be found [here](BALLPythonScripting).

### via BALLView

 * [Visualize the results of your python script in BALLView](Python_UpdateBALLViewSceneWithPython)
 * [Identify neighboring residues in BALLView given a selection](Python_IdentifyNeighborResidues)
 * [Minimize the RMSD of two systems](Python_MinimizeRMSD) 
 * [Remove Water](Python_RemoveWater)
 * [Add missing hydrogens to a system and optimize their positions](Python_AddHydrogensToProtein)
 * [Create simple geometric objects in BALLView](Python_CreateGeometricObjects)
 * [Setup an explicit solvent molecular dynamics (MD) simulation](Python_MDSetup)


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