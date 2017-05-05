# General

# Linux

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


# macOS

## BALL_contrib problems
 * If CMake or the build fails.
    * _Check for XCode or another compatible compiler._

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


# Windows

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