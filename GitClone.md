# Checking out BALL
## Getting the Sources
You decided that you want to risk a life on the bleeding edge and want to download the current development release or an
experimental feature of BALL. For this you need to get the sources from our [git](http://git-scm.org) tree. To do this
install the git packages provided by your distribution or download and compile the git sources from [http://git-scm.org].

After you have installed git open a terminal and navigate to a folder where you want to place the BALL sources. Then type the
following:
{{{
git clone https://bitbucket.org/ball/ball.git BALL
}}}

This will create a folder BALL containing a checkout of the current BALL development sources.
After [compiling](DevelopmentEnvironment) you can start to use the newest BALL features.

## Checking out a feature branch
The great advantage of the git version control system is that it allows the easy creation of code branches that can be used to further develop 
a new feature. BALL makes active use of this feature and so you will find various experimental features that might be of interest for you.
A short description of the feature branches and how to work with branches in general can be found under GitBranch


== Next Step == 
[Setting up an development environment](DevelopmentEnvironment#CMake)