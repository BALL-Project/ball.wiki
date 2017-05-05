# General

## CMake problems
 * _CMake cannot find dependencies like flex, bison, boost, eigen3, qt5, fftw, sip, tbb, or openbabel?_
     * Make sure your ball_contrib build was successful.
     * Make sure you have specified the CMake command line variable BALL_CONTRIB_PATH correctly.


# Linux

## BALL_contrib problems
 * _If CMake or the build fails have a look at official packages we install on our Linux build servers._
    * Ubuntu 14.04: [dependencies_ball.sh](https://abibuilder.informatik.uni-tuebingen.de/archive/contrib/os_support/ubuntu_1604/dependencies_ball.sh)
    * Ubuntu 14.04: [dependencies_ball.sh](https://abibuilder.informatik.uni-tuebingen.de/archive/contrib/os_support/ubuntu_1404/dependencies_ball.sh)
    * Centos 7: [dependencies_ball.sh](https://abibuilder.informatik.uni-tuebingen.de/archive/contrib/os_support/centos_7/dependencies_ball.sh)

## Build problems
 * _BALL build breaks with linker errors concerning boost._
     * Check if you have conflicting boost versions installed.

## Runtime problems
 * _Dynamic libraries not found?_
    * Make sure you set the environment variables correctly.


# macOS

## BALL_contrib problems
 * _If CMake or the build fails._
    * Check for XCode or another compatible compiler.

## Build problems
 * _BALL build breaks with linker errors concerning boost._
     * Check if you have conflicting boost versions installed.

## Runtime problems
 * _Dynamic libraries not found?_
     * Make sure you set the environment variables correctly.


# Windows

## BALL_contrib problems
 * _Build step for Qt5 fails and qt5-build-err.log contains something like_: **nmake fatal error u1077 return code '0x2'**
    * This usually hints at disabled 'NTFS long path support' on Windows and is a bit annoying.
    * Check [this](https://msdn.microsoft.com/en-us/library/windows/desktop/aa365247(v=vs.85).aspx) and [this](https://superuser.com/questions/1119883/windows-10-enable-ntfs-long-paths-policy-option-missing).
    * Please note that this option is not available on all Windows versions.

## Build problems
 * _BALL build breaks with linker errors concerning boost._
     * Check if you have conflicting boost versions installed.

## Runtime problems
 * _BALLView startup fails with:_ '**... procedure entry point XYZ could not be located in the dynamic link library XYZ.dll**'
     * This has been observed for Qt5 library dlls.
     * Check if conflicting Qt5 libraries are listed in PATH before the correct ones.
     * This can happen for a CMake installation that has been added to your PATH (CMake brings Qt5 libs!).