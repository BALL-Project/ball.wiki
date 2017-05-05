## Prerequisites
* Git
* CMake >= 3.1.x
* Python 2.7  

## Build ball_contrib
For more detailed information please also look [here](https://github.com/BALL-Project/ball_contrib).  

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
    * _Ubuntu 14.04: [dependencies_ball.sh](https://abibuilder.informatik.uni-tuebingen.de/archive/contrib/os_support/ubuntu_1604/dependencies_ball.sh)_
    * _Ubuntu 14.04: [dependencies_ball.sh](https://abibuilder.informatik.uni-tuebingen.de/archive/contrib/os_support/ubuntu_1404/dependencies_ball.sh)_
    * _Centos 7: [dependencies_ball.sh](https://abibuilder.informatik.uni-tuebingen.de/archive/contrib/os_support/centos_7/dependencies_ball.sh)_

## CMake problems
 * CMake cannot find dependencies like boost, eigen3, qt5, fftw, sip, tbb, or openbabel?
     * _Make sure your ball_contrib build was successful._
     * _Make sure you have specified the CMake command line variable BALL_CONTRIB_PATH correctly._

## Build problems
 * BALL build breaks with linker errors concerning boost
     * _Check if you have conflicting boost versions installed._

## Runtime problems
 * Dynamic libraries not found?
    * _Make sure you set the environment variables correctly._