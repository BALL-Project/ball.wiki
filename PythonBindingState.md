# State of the Python bindings

This page collects issues of the Python bindings, like untranslated functions, classes, etc.

## Untranslated Functions and Classes

- BALL/MOLMEC/COMMON/support.h: several functions using template types.[[BR]]
- The PersistenceManager is completely unwrapped as it is very tricky (if not impossible) to do right.[[BR]]
- AtomVector derives from std::vector<Atom*>, this should be reflected in the bindings.
- nested classes as in NMRStarFile and HBondProcessor
