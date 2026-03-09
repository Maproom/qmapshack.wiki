[Prev](QMTDocMain) (Manual) | [Home](QMTHome) | [Manual](QMTDocMain) | [Index](QMTAxAdvIndex) | (Overview tool) [Next](OverviewTool)
- - -

***Table of contents***

* [Installation and Setup](#installation-and-setup)
    * [Installation](#installation)
        * [Windows](#windows)
        * [Linux](#linux)
    * [Running](#running)
        * [List of commandline options](#list-of-commandline-options)
    * [Setup](#setup)

* * * * * * * * * *
 
# Installation and Setup

## Installation

### Windows

For 64-bit Windows use the [QMapShack installer binary](https://github.com/Maproom/qmapshack/releases) which installs QMapTool, too.

The Windows installer makes the following changes to environment variables:

* add the installation path to the `PATH` variable,
* set the environment variable `GDAL_DATA` to the `data` subdirectory of the installation directory (contains various `GDAL` files),
* set the environment variable `PROJ_DATA` to the `share` subdirectory of the installation directory (contains various `PROJ` configuration files).

32-bit Windows systems are not supported.

### Linux

Download, unpack and compile the [latest stable release from the download page](https://github.com/Maproom/qmapshack/releases). 

To compile QMapTool, you need to have installed:

* [Qt6](https://www.qt.io/) (at least 6.8)
* [GDAL](https://gdal.org/)
* [PROJ](https://proj.org)
* CMake/Make
* a C++ compiler (supporting C++11)

Prefer installing those dependencies via the distribution's package system.
You also need to **install the development packages** in order to build QMapTool.
 

## Running

To run QMapTool start `qmaptool.exe` in the selected installation path.

Windows users can go to the start menu and select `QMapShack - QMapTool` (remember: QMapTool was installed together with QMapShack!).

After starting QMapTool, the initial user interface is shown:

![QMT initial layout](QMapTool/images/QMTLayout.jpg "QMT initial layout")


### List of commandline options

The following options are available when starting QMT from the commandline:

| Option | Long option | Parameter  | Comment                                        |
|:------:|:-----------:|:----------:|------------------------------------------------|
|*-v*    |*--version*  |            | display version on the console¹ (QMapTool version > 1.19.0)|
|*-n*    |*--no-splash*|            | do not show splash screen|
|*-d*    |*--debug*    |            | enable debug output on the console¹ |
|*-f*    |*--logfile*  |            | enable debug output and write it to file² |
|*-c*    |*--config*   |*&lt;filename&gt;*| read/write the configuration from/to a configuration file|
|*-l*    |*--locale*   |*&lt;code&gt;*| Application locale (QMapTool version >= 1.20.0) |
|        |*--font-family*|*&lt;name&gt;*| Application font family (QMapTool version > 1.20.1) |
|        |*--font-size*|*&lt;size&gt;*| Application font size (QMapTool version > 1.20.1) |  
|*-h*    |*--help*     |            | display help on commandline options on the console¹|

¹&emsp;Version, debug and help output goes to channel _stdout_.  
&emsp; When started from Windows _cmd_ console, _stdout_ is not attached to console and no output is written to console.   
&emsp; To see console output however with Windows, start QMapShack from Windows _powershell_ console  
&emsp; by command `<QMS installation folder>\qmapshack.exe <commandline parameters> 2>&1 | write-output`

²&emsp;Debug output filename  
&emsp; Windows: %temp%\org.qlandkarte.QMapTool.log  
&emsp; Linux: /tmp/org.qlandkarte.QMapTool.log  
&emsp; macOS: ~/Library/Logs/org.qlandkarte.QMapTool.log  

If you start the application without the *-c* option, the configuration will be stored wherever your system stores application configurations. 
Otherwise it is stored in *&lt;filename&gt;* during the QMapTool run.

Remark for Windows users:

There is no default configuration file. Instead, the default configuration is saved in the registry branch
`HKCU\Software\QLandkarte\QMapTool`.

If the configuration does not yet exist, then QMapTool uses it's default configuration location as mentioned above and the 
configuration is written to that location during the QMapTool run.

The configuration location keeps information about the

* setup of the user interface,
* setup of each of the available tools,
* user-defined setup values.

Configuration files are standard INI files and can be edited (be careful!).

The *-c* option is pretty handy if you start QMapTool from a memory stick and want to take your
configuration with you.


## Setup

QMapTool needs some setup to run properly. The user should carry out the following setup steps before working with QMT:

1. Select the menu item `Setup - Ext.tools` and fill in the requested paths to the GDAL package (QMT is trying to find these paths automatically):

    ![Setup of external tools](QMapTool/images/SetupExternals.jpg "Setup of external tools")
    
    _Remarks:_

    * The first 4 settings are related to GDAL tools used in QMT.
    * The last setting points to an auxiliary executable created in the QMT compiler run.
    * All the executables used in this setup are distributed with the Windows installer and are located in the QMT installation path.
    
1. Select the menu item `Setup - Setup units` and select your unit (Nautical, imperial, or metric).
1. Select the menu item `Setup - Setup coord.format` and select your favorite coordinate format.
1. Until you know how to work with QMT leave the menu entry `Setup - Show tool help` selected (this displays quite a few useful help texts for the
   available tools).
1. Select the menu entry `Window - Shell` if you want to see the progress of calls to the GDAL tools in a shell window (recommended - you can see the end of
   longer calculations).
   
   
    
- - -
[Prev](QMTDocMain) (Manual) | [Home](QMTHome) | [Manual](QMTDocMain) | [Index](QMTAxAdvIndex) | [Top](#) | (Overview tool) [Next](OverviewTool)
