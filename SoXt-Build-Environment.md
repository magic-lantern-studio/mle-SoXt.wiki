This page descibes how to build the SoXt GUI for Coin 3D.

## Table of Contents

- [Download the Source](#download-the-source)
  * [Use the Magic Lantern Branch](#use-the-magic-lantern-branch)
- [SoXt Build Instructions](#soxt-build-instructions)
  * [Dependencies](#dependencies)
  * [Configure the Build Directory](#configure-the-build-directory)
  * [Build the SoXt Library](#build-the-soxt-library)
  * [Install the SoXt Librry](#install-the-soxt-library)

-----

## Download the Source
The Wizzer Works Coin 3D SoXt source code resides on Github (https://github.com/magic-lantern-studio/mle-SoXt). It is in a Git repository and the following command can be used to retrieve the source:

~~~~~
git clone git@github.com:magic-lantern-studio/mle-SoXt.git coin3d-soxt-code
~~~~~

### Use the Magic Lantern Branch
To build the source modified for the Wizzer Works Magic Lantern project, switch to the magiclantern branch:

~~~~~
git checkout magiclantern
~~~~~

Note that the master branch contains the source from the original Coin3D SoXt v1.3.0 tar package. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern.

## SoXt Build Instructions
These instructions focus on building the SoXt GUI library using the Wizzer Works source distribution. The instructions are geared towards an Ubuntu 16.04 LTS host development platform.

### Dependencies
SoXt has the following dependencies:

~~~~~
sudo apt-get install libmotif-dev libxmu-dev libxpm-dev 
~~~~~

### Configure the Build Directory
Build the libraries and distribution elements (i.e. documentation) in a separate directory. Be sure to enable the HTML and man page generation.

~~~~
mkdir soxt-build
cd soxt-build
../coin3d-soxt-code/configure --enable-html --enable-man
~~~~

### Build the SoXt Library
Build the SoXt library, libSoXt.so:

~~~~
make
~~~~

### Install the SoXt Library
To install the library, header files and documentation, do the following:

~~~~
make install
~~~~

The library will be installed in */usr/local/lib/libSoXt.so*. The header files will be installed in the */usr/local/include* directory. HTML pages are populated in the */usr/local/share/doc/soxt/html* directory. The manual pages are installed into */usr/local/man*.