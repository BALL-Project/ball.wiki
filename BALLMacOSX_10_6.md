BALL on MacOS X 10.6 (Snow Leopard)
===================================
Since we are having some issues with the the libraries shipped as contrib-package, here is a tutorial on how to use MacPorts to install the required libraries.

## General Information
If you are not familiar with MacPorts, we strongly recommend reading about the risks on the [MacPorts homepage](http://www.macports.org/). Following this tutorial will lead to a major change of your gcc-version. In case you are currently working with gcc on other projects, be aware of the fact that *compilation of your sourcecode may fail afterwards! * (though the default gcc-version can be changed any time)

## Installing MacPorts
Go to [http://www.macports.org/install] and download the latest version.

Install the software by mounting the *.dmg-file and running the installer.

After installation is finished you should be able to run
{{{
$ port version
Version: 1.8.2
}}}

## Installing required libraries
In order to be able to compile BALL you have to install some ports, which is in general done by executing
{{{
$ sudo port install PORTNAME
}}}

In this case you have to execute the following command to install all necessary libraries. Be careful, this may take *HOURS! *

{{{
$ sudo port install gcc45 gcc_select cmake boost fftw-3-long flex bison glew gsl-devel lp_solve qt4-mac-devel python26 python_select py26-sip
}}}

After MacPorts was able to install all the ports, one has to set the gcc-version installed with MacPorts as default

{{{
$ sudo gcc_select mp-gcc45
}}}

The same procedure has to be applied for Python

{{{
$ sudo python_select python26
}}}

## Compiling BALL
Have a look at [wiki:GitClone] on how to download the latest sourcecode of BALL (this step is necessary due to some crucial bugfixes which are not included in the distributed version!)

The compilation is very similar to the process stated on the [wiki:DevelopmentEnvironment] page, but step 5. has to be changed, because there is a problem with finding the SIP library

{{{
$ sudo cmake .. -DSIP_INCLUDE_DIR=/opt/local/Library/Frameworks/Python.framework/Versions/2.6/include/python2.6/ -DSIP_EXECUTABLE=/opt/local/Library/Frameworks/Python.framework/Versions/2.6/bin/sip
}}}

But be careful, the directories stated above are only valid for standard installations of MacPorts and the installed ports.

## Using BALL
For instructions on how to use CMake to compile your projects (with BALL) have look at [wiki:UsingCMakeExternally]. Unfortunately you have to keep the directory you compiled BALL out of, because BALL_DIR has to be set to a subdirectory of it.
