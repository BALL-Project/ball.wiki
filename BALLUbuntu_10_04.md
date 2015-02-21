BALL in Lucid Lynx (Ubuntu 10.04)
=================================

Version 1.3.2 of the BALL projects is included in Lucid Lynx, the lateset LTS version of Unbuntu (10.04), and will be included in the upcoming debian release (squeeze). 

## BALLView
In order to use BALLView, install the *ballview* package:
```sh
sudo apt-get install ballview
```
BALLView should then be available under "Programs->Education->Science".

## BALL library
The packages *libball1.3-dev* and *libballview1.3-dev* provide everything that is needed to develop programs that use the BALL and VIEW libraries.
```sh
sudo apt-get install libball1.3-dev libballview1.3-dev
```

To use these libraries, it should be sufficient to add *-lBALL* and, if required, *-lVIEW* to the call of your linker, so, e.g.,
```sh
g++ test.C -o test -lBALL
```
should do the trick.

If you want to build your own version of BALL, 
```sh
sudo apt-get build-dep ball
```
will install all necessary dependencies. Learn how to get the latest source code and how to compile it [look here](DevelopmentEnvironment#CMake).

## BALL python
Python bindings will be installed together with BALLView, but can also be installed seperately through the packages 
*python-ball* and *python-ballview*.
```sh
sudo apt-get install python-ball python-ballview
```

To use them, an ```import BALL``` and ```import VIEW``` should suffice. 
For more information to using BALL python see [here](BALLPythonScripting).

## Documentation
The reference documentation for the library can be installed through the package *libball1.3-doc*.
```sh
sudo apt-get install libball1.3-doc
```


*Please note that the first versions of the packages show an inconsistency that does not allow to use the python bindings from BALLView. This will be fixed as soon as possible and pushed as an update.*