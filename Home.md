# GRTensorIII

## Current Version

Version 1.1, released January 3, 2017
Fixes for:
*  makeg with expressions
* correct operation of cancel in Maplet input
* qload metric path/missing metric fix

## About
GRTensorIII is a package for the Maple computer algebra system to perform component and basis calculations for General Relativity. It defines a large number of standard tensor, basis and NP objects. It also allows new objects to be defined and calculated. It is used to calculate objects of interest in specific spacetimes. It allows the entry of new spacetimes in tensor or basis form interactively. 

GRTensorIII requires Maple from http://www.maplesoft.com/

GRTensorIII is intended to work on all versions of Maple on PC, Mac or Linux. It has been validated on Mac (ElCap/Sierra), Linux (Ubuntu 14.04) using Maple 2015 and 2016. Please report any compatibility issues to the support email ```grtensor3@gmail.com```. 

## Downloading
### Non-GIT users:
The GITLAB Project toolbar contains an icon for downloading a compressed copy of the archive.
 1. Click the "Code" tab in the GitHub toolbar above this page
 2. Click the green "Clone or Download" button on the right-hand side
 3. Select "Download ZIP"

### Git Users
Clone the repository in a directory on your computer. 
```git clone https://github.com/grtensor/grtensor.git```

## Setup
GRTensorIII is provided as Maple package in the ```lib/``` directory of the project. This lib directory needs to be included in your Maple library path. 

This can be accomplished in a Maple session with a command like (changing the path to the directory on your system):
```
libname := libname,"/User/peter/maple/grtensor/lib";
```
Alternately, this command can be placed in the ```.mapleinit``` file in the home directory on your computer. 

With the library path established, GRTensorIII can be loaded via:
```
with(grtensor);
```
And the output will be:
```
                         "GRTensor III"
  "Copyright 2016, Peter Musgrave, Denis Pollney, Kayll Lake"
                         "grtensor.org"
[autoalias, gralter, grcalc, grcalcalter, grcomponent, grdebug, 

  grdef, grdisplay, grinit, grload, grloaddef, grmap, groptions, 

  grsavedef, grtestinput, makeg, nptetrad, qload]
```

It is then useful to ensure you have a suitable path set for loading and saving metrics. This is controlled by the global variable ```grOptionMetricPath```.  The current option settings are displayed with the command ```groptions();```. The grtensor distribution includes a directory with some useful metrics in ```metrics/```.

```grOptionMetricPath``` can be configured by assignment in the Maple session or set in your ```.mapleinit``` file. 

GRTensorIII contains a new option variable ```grOptionMapletInput``` (default ```true```).  More recent Maple releases have made dialog box input the default mode. The interactive routines in GRTensorIII now use these dialogs by default. If this is not desired, set this option variable to ```false```. See ```?groptions``` for a description of all the options for GRTensorIII.

## Getting Started

There are multiple approaches to get started with GRTensor:

*  consult the built in help. ```?grtensor``` and ```?grt_commands``` are a good starting point
* open one of the sample worksheets in the ```worksheets``` directory
* read the PDF docs, typically starting with ```grIntro.pdf``` in the ```docs/``` directory. 

## Support Questions
You can contact support at ```grtensor3@gmail.com```. 