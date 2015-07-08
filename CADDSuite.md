# What is CADDSuite?
CADDSuite is a toolbox offering modular tools for most commonly used tasks in the field of computer-aided drug design (CADD) such as Ligand- and Protein preparation, Docking, and QSAR. These tools have the same interface and can be used to create CADD workflows.

# How do I get CADDSuite tools?
CADDSuite can be installed by cloning the BALL repository and following the build procedure:

1) Clone the repository
```
git clone https://bitbucket.org/ball/ball.git
cd ball
mkdir build
cd build
```

2) Configure cmake **with ballaxy tools** (i.e. all BALL tools)
```
cmake .. -DBALL_BUILD_BALLAXY=ON
make
```
if you use the contrib for the packages BALL depends on you have to add the contrib-path, too:
```
cmake .. -DBALL_BUILD_BALLAXY=ON -DBALL_CONTRIB_PATH=<path_to_your_contrib>
make 
```

    * If you want to build packages (currently mostly interesting on MacOS and Windows), add the flag "-DBALL_ENABLE_PACKAGING=true" to the cmake command line and run "make package" instead of a plain make.
    * If the make process completed successfully you are done with the installation of BALL - Congratulations!
    * The CADDsuite tools can be found at the **bin/TOOLS** subdirectory of your build directory.

3) Set environment variables
```
BALL_DATA_PATH: <ball_directory>/data
BALLVIEW_DATA_PATH: <ball_directory>/data 
BALL_TEST_DATA_PATH: <ball_directory>/source/TEST/data
PYTHONPATH: <python_installation> (only required if you installed the python bindings and not needed for CADDSuite)
```
where <ball_directory> is the directory containing the ball installation including the data, source, and build folder.

4) Run tests
```
make build_tests 
make test

# Don't forget to set the BALL_TEST_DATA_PATH before running make test!
```

6) Run the CADDSuite tools
After this, you can directly start the tools which are located in the directory ball/build/bin/TOOLS/. 

If no parameters are specified, each tool will display a documentation of its parameters and a descriptions of its function and use. You can try running the ProteinProtonater tool, for example by

```
<path to ball dir>/ball/build/bin/TOOLS/ProteinProtonator
```