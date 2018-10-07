# GRTensorIII
Oct 1, 2018: GRIII is now compatible with Maple 2018. Fix in version 2.2
- fix [Issue 30](https://github.com/grtensor/grtensor/issues/30)
- fix [Issue 31](https://github.com/grtensor/grtensor/issues/31)
- fix [Issue 29](https://github.com/grtensor/grtensor/issues/29)

## Current Version
Version 2.1.3, April 10, 2017
- fix [Issue 16](https://github.com/grtensor/grtensor/issues/16)
- fix [Issue 15](https://github.com/grtensor/grtensor/issues/15)

Version 2.1.2, released April 9, 2017
- fix issue with unassigned nsign object in junction calculations
- add help for spacetime()
- convert all junction worksheet examples to use spacetime (no junction metrics required)

Version 2.1.1, released April 2, 2017.
Version 2.1 introduces new functionality: 
spacetime()
- allows definition of a spacetime with a line-element or metric component parameters as part of the command
- no longer need to use a metric file and allows worksheets to be self-contained
- see the worksheets/intros directory for examples. 

Added some improvements to the grtransform command and created some examples from Carroll (see worksheets/intros)

Added grload() modification to allow grload() with no arguments to open a file browser. 

Critical bug fix: grdef (see Issue #13)

Fixes for:
* Issue #10 grtransform co-ordinates
* Issue #9 missing help text for grt_objects

The worksheets directory has been re-organized and a few new examples created:
* intros/kerr_killing_tensor
* junctions/curzon_wormhole

## About
GRTensorIII is a package for the Maple computer algebra system to perform component and basis calculations for General Relativity. It defines a large number of standard tensor, basis and NP objects. It also allows new objects to be defined and calculated. It is used to calculate objects of interest in specific spacetimes. It allows the entry of new spacetimes in tensor or basis form interactively. 

GRTensorIII requires Maple 18 or later from http://www.maplesoft.com/

GRTensorIII is intended to work on all platforms (PC, Mac or Linux). It has been validated on Mac (ElCap/Sierra), Linux (Ubuntu 14.04) using Maple 2015 and 2016. Please report any compatibility issues to the support email ```grtensor3@gmail.com```. 

## Downloading
### Non-GIT users:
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

For Windows users (DOUBLE backslashes!!):
```
libname := libname, "D:\\grtensor\\released\\grt3\\lib"
```
If the library is not found the cryptic error message will say something like: "with expects it's first argument to be of type...."

Alternately, this command can be placed in the Maple init file in the home directory on your computer. See [Maple Init File](https://www.maplesoft.com/support/help/maple/view.aspx?path=worksheet/reference/initialization)

GRIII can then be loaded via:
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