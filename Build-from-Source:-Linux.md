## Prerequisites
* Git
* CMake >= 3.1.x
* Python 2.7  

## Build ball_contrib
    git clone https://github.com/BALL-Project/ball_contrib.git
    cd ball_contrib
    mkdir build
    cd build
    cmake ..
    make

    // Get a coffee and be patient, this can take hours ...

## Build BALL
    git clone https://github.com/BALL-Project/ball.git
    cd ball
    mkdir build
    cd build
    cmake .. -DBALL_CONTRIB_PATH=<path_to_ball_contrib>/build/install
    make

## Setup Environment
    export BALL_DATA_PATH=<path_to_ball>/data
    export LD_LIBRARY_PATH=<path_to_ball_contrib>/build/install/lib:$LD_LIBRARY_PATH
    export PYTHONPATH=<path_to_ball>/build/lib:$PYTHONPATH

## Optional: Build and Run Unit Tests
    cd <path_to_ball>/build
    make build_tests
    ctest

Currently, the following tests may fail. _Please don't report this in our issue tracker_:
 * AmberFF_test
 * AssigneBondOrderProcessor_test2 

---
# Troubleshooting

## BALL_contrib problems
 * If CMake or the build fails have a look at official packages we install on our Linux build servers.
    1. Ubuntu 14.04: [link](https://abibuilder.informatik.uni-tuebingen.de/archive/contrib/os_support/ubuntu_1604/dependencies_ball.sh)
    2. Ubuntu 14.04: [link](https://abibuilder.informatik.uni-tuebingen.de/archive/contrib/os_support/ubuntu_1404/dependencies_ball.sh)
    3. Centos 7: [link](https://abibuilder.informatik.uni-tuebingen.de/archive/contrib/os_support/centos_7/dependencies_ball.sh)

## CMake problems
 * CMake cannot find dependencies like boost, eigen3, qt5, fftw, sip, tbb, or openbabel?
     * _Make sure your ball_contrib build was successful_.
     * _Make sure you have specified the CMake command line variable BALL_CONTRIB_PATH correctly_.

## Build problems
 * BALL build breaks with linker errors concerning boost
     * _Check if you have conflicting boost versions installed_.

## Runtime problems
 * Dynamic libraries not found?
    * _Make sure you set the environment variables correctly._