## Prerequisites
* Git
* CMake >= 3.1.x
* Python 2.7  
* Perl: [ActivePerl](http://www.activestate.com/activeperl/downloads)
* Visual Studio >= 2013

## Build ball_contrib
    git clone https://github.com/BALL-Project/ball_contrib.git
    cd ball_contrib
    md build
    cd build
    cmake .. -G "Visual Studio 12 2013 Win64"
    msbuild /p:Configuration=Release BALL_contrib.sln

    // Get a coffee and be patient, this can take hours ...

## Build BALL
     // Bin folder of ball_contrib build is required
     set PATH=<path_to_contrib>\build\install\bin;%PATH%

     // Now start over with BALL
     git clone https://github.com/BALL-Project/ball.git
     cd ball
     md build
     cd build
     cmake .. -G "Visual Studio 12 2013 Win64" -DBALL_CONTRIB_PATH=<path_to_ball_contrib>\build\install
     msbuild /p:Configuration=Release BALL.sln

## Setup Environment
    set BALL_DATA_PATH=<path_to_ball>\data
    set PATH=<path_to_ball_contrib>\build\install\lib;<path_to_ball>\build\bin\Release;%PATH%
    set PYTHONPATH=<path_to_ball>\build\bin\Release;%PYTHONPATH%

## Optional: Build and Run Unit Tests
    cd <path_to_ball>\build
    msbuild /p:Configuration=Release /p:Platform=x64 build_tests 
    ctest

Currently, the following tests may fail. _Please don't report this in our issue tracker_:
 * AmberFF_test
 * AssigneBondOrderProcessor_test2 

## Troubleshooting
 * CMake cannot find dependencies like flex, bison, boost, eigen3, qt5, fftw, sip, tbb, or openbabel?
     1. _Make sure your ball_contrib build was successful_.
     2. _Make sure you have specified the CMake command line variable BALL_CONTRIB_PATH correctly_.
 * BALL build breaks with linker errors concerning boost
     1. _Check if you have conflicting boost versions installed_.