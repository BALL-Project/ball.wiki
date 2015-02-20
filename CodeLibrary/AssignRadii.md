# How can radii be assigned?

Use BALL's `AssignRadiusProcessor`.
There exist several radii definition files in BALL/data, e.g. `PARSE.siz`.

## C++
{{{
TO BE DONE
}}}

## python
{{{
#!python
from BALL import *

protein = Protein()

arp = AssignRadiusProcessor("radii/PARSE.siz")
protein.apply(arp)
}}}