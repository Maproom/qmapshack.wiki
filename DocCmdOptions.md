[Prev](DocGettingStarted) (Getting started) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Install Maps & DEM Data) [Next](DocInstallMapDem)
- - -

***Table of contents***

* [Commandline parameters](#commandline-parameters)

* * * * * * * * * *
 
# Commandline parameters

| Option | Long option | Parameter  | Comment                                        |
|:------:|:-----------:|:----------:|------------------------------------------------|
|*-v*    |*--version*  |            | display version on the console¹ (QMapShack version > 1.19.0)|
|*-n*    |*--no-splash*|            | do not show splash screen|
|*-d*    |*--debug*    |            | enable debug output on the console¹ |
|*-f*    |*--logfile*  |            | enable debug output and write it to file² |
|*-c*    |*--config*   |*&lt;filename&gt;*| read/write the configuration from/to a configuration file|
|*-l*    |*--locale*   |*&lt;code&gt;*| application locale (QMapShack version >= 1.20.0) |
|        |*--font-family*|*&lt;name&gt;*| application font family (QMapShack version > 1.20.1) |
|        |*--font-size*|*&lt;size&gt;*| application font size (QMapShack version > 1.20.1) |  
|        |*--style*|*&lt;name&gt;*| Qt style³ |  
|*-h*    |*--help*     |            | display help on commandline options on the console¹|

¹&emsp;Version, debug and help output goes to channel _stdout_.  
&emsp; When started from Windows _cmd_ console, _stdout_ is not attached to console and no output is written to console.   
&emsp; To see console output however with Windows, start QMapShack from Windows _powershell_ console  
&emsp; by command `<QMS installation folder>\qmapshack.exe <commandline parameters> 2>&1 | write-output`  
&emsp; If you encounter unreadable characters, switch _powershell_ console to UTF-8 encoding  
&emsp; by command `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8` before

²&emsp;Debug output filename  
&emsp; Windows: %temp%\org.qlandkarte.QMapShack.log  
&emsp; Linux: /tmp/org.qlandkarte.QMapShack.log  
&emsp; macOS: ~/Library/Logs/org.qlandkarte.QMapShack.log  

³&emsp;Qt style  
&emsp; Names of all available Qt styles for current platform are shown.  
&emsp; Default Qt style depends on platform, recommended Qt style is *Fusion*.  
&emsp; To force Qt style *Fusion*, either start QMapShack from command line ...  
&emsp; Windows: `<QMS installation folder>\qmapshack.exe --style Fusion`  
&emsp; Linux: `<QMS installation folder>/qmapshack --style Fusion`  
&emsp; macOS: `open -a QMapShack --args --style Fusion`  
&emsp; ... or create a desktop starter supplying application with parameter `--style Fusion`.  

If you start the application without the *-c* option, the configuration will be stored wherever your system stores application configurations. Otherwise it is stored in *&lt;filename&gt;* during the QMapShack run.

Remark for Windows users:

There is no default configuration file. Instead, the default configuration is saved in the registry branch `HKCU\Software\QLandkarte\QMapShack`.

If the configuration does not yet exist, then QMapShack uses it's default configuration location mentioned above and the configuration is written to that location during the QMapShack run.

The configuration location keeps information about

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
