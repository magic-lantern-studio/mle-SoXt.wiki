This page describes how to build version 1.4.0 the SoXt GUI for Coin 3D. These instructions use the new CMake build environment (autoconf method has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

## Table of Contents
* [Download the Source](#download-the-source)

# Download the Source

The Coin 3D SoXt source code resides on Github (https://github.com/coin3d/soxt). It is in a Git repository and the following command can be used to retrieve the source:

````
git clone --recurse-submodules https://github.com/coin3d/soxt soxt
````

# SoXT Build Instructions

These instructions focus on building the SoXt GUI library using CMake. The instructions are geared towards an Ubuntu 18.04 LTS host development platform.

## Dependencies

SoXt has the following dependencies:

````
sudo apt-get install libmotif-dev libxmu-dev libxpm-dev
````