Welcome to the full documentation of `techmanpy`! This Wiki has two main objectives:  
1. Explan how to set up your Techman robot to allow for external communication
2. Provide a reference and explanation of all library functions

## Before you get started
Install `techmanpy` with:
```
$ python3 -m pip install techmanpy
```
Note that this requires python 3.8 or higher.

## Robot setup
Follow the [Robot Preparation](https://github.com/jvdtoorn/techmanpy/wiki/Robot-Preparation) page to get your Techman robot ready for external communication. This will go through the required TMFlow settings and ethernet configuration.  
This page also provides some troubleshooting.

## Library
After being successfully connected to your robot, go through the [Library](https://github.com/jvdtoorn/techmanpy/wiki/Library) page to discover all available functions for interaction. This is split up into three components:
1. Functions to interact with the [TMFlow Server](https://github.com/jvdtoorn/techmanpy/wiki/TMFlow-Server), used to get and set internal parameters.
2. Functions to query the [Project Status](https://github.com/jvdtoorn/techmanpy/wiki/Project-Status).
3. Functions to send motion commands using the [External Script](https://github.com/jvdtoorn/techmanpy/wiki/External-Script) interface.