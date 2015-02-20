# How to added caps to a peptide?

BALL offers an _PeptidCapProcessor_ that adds caps (ACE front, back NME) to a peptide.

== C++ == 
 

== python == 

{{{
#!python

import BALL

pb = BALL.PeptideBuilder("ARNDHPKLR")
db = BALL.FragmentDB("")
pb.setFragmentDB(db)
prot = pb.construct()
print prot.countAtoms()
pep = BALL.PeptidCapProcessor()
prot= pb.construct()
prot.apply(pep)
prot.countAtoms()
}}}