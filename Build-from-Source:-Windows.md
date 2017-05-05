## Prerequisites
* Git
* CMake >= 3.1.x
* Python 2.7  
* Perl: [ActivePerl](http://www.activestate.com/activeperl/downloads)
* Visual Studio >= 2013

## Build ball_contrib
For more detailed information please also look [here](https://github.com/BALL-Project/ball_contrib).  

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
  
---
# Troubleshooting

## BALL_contrib problems
 * Build step for Qt5 fails and qt5-build-err.log contains something like: **nmake fatal error u1077 return code '0x2'**
    * _This usually hints at disabled 'NTFS long path support' on Windows and is a bit annoying._
    * _... check [this](https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx) and [this](https://superuser.com/questions/1119883/windows-10-enable-ntfs-long-paths-policy-option-missing)_
    * _Please note that this option is not available on all Windows versions._

## CMake problems
 * CMake cannot find dependencies like flex, bison, boost, eigen3, qt5, fftw, sip, tbb, or openbabel?
     * _Make sure your ball_contrib build was successful_.
     * _Make sure you have specified the CMake command line variable BALL_CONTRIB_PATH correctly_.

## Build problems
 * BALL build breaks with linker errors concerning boost
     * _Check if you have conflicting boost versions installed_.

## Runtime problems
 * BALLView startup fails with: '**... procedure entry point XYZ could not be located in the dynamic link library XYZ.dll**'
     * _This has been observed for Qt5 library dlls_.
     * _Check if conflicting Qt5 libraries are listed in PATH before the correct ones_.
     * _This can happen for a CMake installation that has been added to your PATH (CMake brings Qt5 libs!)_.