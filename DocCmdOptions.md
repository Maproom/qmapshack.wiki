[Prev](DocGettingStarted) (Getting started) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Install Maps & DEM Data) [Next](DocInstallMapDem)
- - -

***Table of contents***

* [Commandline parameters](#commandline-parameters)

* * * * * * * * * *
 
# Commandline parameters

| Switch | Parameter  | Comment                                        |
|:------:|:----------:|------------------------------------------------|
|*-d*    |            | enable debug output on the console¹ |
|*-f*    |            | enable debug output and write it to the file *%temp%\org.qlandkarte.QMapShack.log* (Windows only) |
|*-c*    |*\<filename>*| read/write the configuration from/to a configuration file|
|*-l*    |*\<code>*| QMapShack application locale (QMapShack version >= 1.20.0) |
|*-n*    |            | do not show splash screen|
|*-v*    |            | display version on the console¹ (QMapShack version > 1.19.0)|
|*-h*    |            | display help on commandline options on the console¹|

¹&emsp;Debug, version and help output goes to channel _stdout_.  
&emsp; When started from Windows _cmd_ console, _stdout_ is not attached to console and no output is written to console.   
&emsp; To see console output however with Windows, start QMapShack from Windows _powershell_ console  
&emsp; by command `<QMS installation folder>\qmapshack.exe <commandline parameters> 2>&1 | write-output`

If you start the application without the *-c* option the configuration will be stored wherever your system stores application configurations otherwise it is stored in *<filename>* at the end of a QMapShack run.

Remark for Windows users:

There is no default configuration file. Instead, the default configuration is saved in the registry branch
"HKCU\Software\QLandkarte\QMapShack".

If the configuration file does not yet exist then QMapShack is started with its default layout (configuration) shown at the top of this page and the configuration is written to the file at the end of the QMapShack run.

The configuration file keeps information about

* the databases used,

* the routing information used,

* the map views with their structure,

* other user interface properties.

Configuration files are standard INI-files and can be edited (be careful!).

The *-c* option is pretty handy if you start QMapShack from a memory stick and want to take your
configuration with you.

It is handy too for the definition of a top level basic data structure. The user can define and use different configuration files and in doing so define separate data and map sets (e.g. referring to different countries).
As a consequence QMapShack starts much faster due to the fact that less map data must be loaded.

- - -
[Prev](DocGettingStarted) (Getting started) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | [Top](#) | (Install Maps & DEM Data) [Next](DocInstallMapDem)
