# Using CMake for external programs

Recent versions of BALL (> 1.3.2) use the CMake build system. When BALL is compiled, it generates files telling CMake how to link against it.
If you also want your external programs to use CMake this guide is for you.

1.First of all you need to create a file CMakeLists.txt with the following content:
``` cmake
#The name of the project to build
PROJECT(BALL_EXAMPLE)

# We currently require at least version 2.6 of cmake
CMAKE_MINIMUM_REQUIRED(VERSION 2.6)

# The path to the BALLConfig.cmake file. Usually located
# in the build directory of your BALL installation
SET(BALL_DIR "/path/to/BALL/build/cmake")

# Make cmake read the BALL configuration files
FIND_PACKAGE(BALL REQUIRED)

# Set BALL specific includes and compilerflags
INCLUDE_DIRECTORIES(${BALL_INCLUDE_DIRS})
ADD_DEFINITIONS(${BALL_ADDCXX_FLAGS} ${BALL_DEFINITIONS})

# Tell cmake to generate an executable called example that depends
# on the file example.cpp
ADD_EXECUTABLE(example example.cpp)

# Link example against BALL
TARGET_LINK_LIBRARIES(example BALL)
```
 and place it in the directory where your project sources (e.g. example.cpp) are located.

1.Create a directory named _build_
1.Change to this directory and type
```
cmake .. && make
```
1.You are done ;-)