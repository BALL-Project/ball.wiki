
# How can I iterate over all atoms of a molecule or atomContainer?

Iterate over all atoms of a molecule or atomContainer using BALL's AtomIterator:

## C++

{{{
#!cpp
#include <BALL/KERNEL/atom.h>
#include <BALL/KERNEL/PTE.h>

using namespace BALL;
...
Molecule mol;
...
AtomIterator ait = mol.beginAtom();
for (; +ait; ++ait)
{
  std::cout << ait->getElement().getSymbol() << std::endl;

  // Get a pointer to the current atom by
  Atom* atom = &*ait;
}
}}}

*Note* that _+ait _ equals  _ait != mol.endAtom()_ !

*Note also*: Never try to add or remove atoms from the molecule while iterating over it! Your program will crash!

A more elegant way to iterate over all atoms is to use the _FOREACH_-macro:

{{{
#!cpp
#include <BALL/KERNEL/forEach.h>
#include <BALL/KERNEL/PTE.h>

using namespace BALL;
...
AtomContainer* ac = RTTI::castTo<AtomContainer>(mol);
AtomIterator ait;
BALL_FOREACH_ATOM(*ac, ait)
{
   std::cout << ait->getElement().getSymbol() << std::endl;
}
}}}

*Note*: the `FOREACH`-macro gets an AtomContainer. BALL-objects, that can be runtime-cast to an AtomContainer are for example
a Chain, a Residue, a Molecule, a Protein, or a System.

## python
{{{
#!python
import sys
from BALL import *

# read the PDB-file into a BALL::System
f = PDBFile(sys.argv[1])
S = System()
f.read(S)
 
# check the first molecule
mol = S.getMolecule(0)

for atom in atoms(mol):
  print "Atom: ", atom.getElement().getSymbol()

}}}