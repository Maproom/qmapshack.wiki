Prev () | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Install QMapShack) [Next](DocGetQMapShack)
- - -

# QMapShack Manual

![start](images/maproom1.png)

**Note**: As the software is subject to constant development progress, this manual will
always reflect just a snapshot of the current state. Screenshots seen in this manual might 
not reflect the current appearance of the program. The manual will be updated if there are 
large changes to the GUI. However, smaller changes will be ignored. 

Users can find short quickstart help here:

* ![UK flag](images/DocGettingStarted/FlagUk.jpg)  [__Quick start__](https://maproom.github.io/qmapshack/en/pages/quickstart.html "English quick start in the manual")
* ![German flag](images/DocGettingStarted/FlagDe.jpg)  [__Schnellstart__](https://maproom.github.io/qmapshack/de/pages/quickstart.html "German quick start in the manual")
* ![Spanish flag](images/DocGettingStarted/FlagEs.jpg)  [__Inicio rápido__](https://maproom.github.io/qmapshack/es/pages/quickstart.html "Spanish quick start in the manual")
* ![Italian flag](images/DocGettingStarted/FlagIt.jpg)  [__Guida rapida__](https://maproom.github.io/qmapshack/it/pages/quickstart.html "Italian quick start in the manual")
* ![Russian flag](images/DocGettingStarted/FlagRu.jpg)  [__Быстрый старт__](DocQuickStartRussian "Russian quickstart description")
* ![French flag](images/DocGettingStarted/FlagFr.jpg)  [__Démarrage rapide__](DocQuickStartFrench "French quickstart description")

## Basic usage

* Installing QMapShack

    * [Install QMapShack](DocGetQMapShack)
    * Compile instructions
        * Windows
            * [Windows with VisualStudio 2013](BuildWindowsVisualStudio2013)
            * [Windows with VisualStudio 2017](BuildWindowsVisualStudio)
            * [Windows with VisualStudio 2017 & PROJ version 8](BuildWindowsVisualStudio_QMSv116) 
            * [GDAL support for additional map formats](BuildWindowsGdalWithAdditionalFormats)
            * [Build QMapShack for Windows using GISInternals](BuildWindowsGisinternals)
        * Linux with QMapShack versions < 1.16.0
            * [Ubuntu-14.04](Ubuntu-14.04-HowTo)
            * [Ubuntu-18, Ubuntu-20](Ubuntu-HowTo)
            * [Linux Mint 19.x](BuildLinuxMint19)
        * Linux with QMapShack versions >= 1.16.0
            * [Ubuntu version < 22.04](BuildUbuntuPROJ8)
            * [Ubuntu version 22.04](BuildUbuntu22-04)
            * [Linux Mint 20.1](BuildLinuxMintPROJ8)
        * Linux with QMapShack versions >= 1.18.0
            * [Fedora](BuildFedora)
            * [Ubuntu 24.04.3](Build-Ubuntu-24-04-3)
        * [macOS](BuildOSX)
    * [QMapShack AppImages for some Linux versions](DocQMSAppImage)    
    * [Create Offline Documentation](OfflineDocumentation)

* Using QMapShack

    * [Getting started](DocGettingStarted)
    * [Commandline parameters](DocCmdOptions)
    * [Install Maps & DEM Data](DocInstallMapDem)
        * [Maps & DEM](DocBasicsMapDem)
        * [Control maps and DEM files](DocControlMapDem)   
        * [Sources of QMapShack-compatible maps and elevation data](DocMapDemSources)
    * [Working with Projects](DocWorkingWithProjects)
        * [Handle GPX and QMS files](DocHandleGpxFiles)
        * [Search data](DocDataSearch)
        * [Geosearch](DocSearchGoogle)
    * [Data in QMapShack](DocGisItems)
        * [Create and edit multi-point data)](DocGisItemsEditMultiple)
        * [Tracks](DocGisItemsTrk)
            * [Track information](DocGisItemsTrkInfo)
            * [Working with track graphs](DocGisItemsTrkGraphs)
            * [Editing elevation data](DocGisItemsTrkElevation)       
            * [Track ranges](DocGisItemsTrkRange)            
            * [Track filters](DocGisItemsTrkFilters)     
        * [Routes and routing](DocGisItemsRte)
            * [Routing in QMapShack](DocGisItemsRouting)
        * [Waypoints](DocGisItemsWpt)
        * [Points of interest (POI)](DocGisItemsPOI)
        * [Areas](DocGisItemsArea)
        * [Realtime data](DocRealtime)   
    * [Database](DocGisDatabase)
        * [Workspace and Database](DocGisDatabaseWorkspaceDatabase)
        * [Add/Remove/Synchronize/Search a Database](DocGisDatabaseAddRemove)
        * [Folders and Items](DocGisDatabaseFoldersItems)
        * ['Lost & Found' Folder](DocGisDatabaseLostFound)
    * [GPS Devices](DocGisDevices)
    * [Text Editor Templates](DocGisTemplates)

## Advanced usage

* [Databases and projects](AdvProjects)
    * [General Actions](AdvProjActions)
* [Details of map use](AdvMapDetails)
    * [Tips & tricks for online maps](DocMapsTipsOnline)
    * [Tips & tricks for raster maps, vector maps, and elevation data](DocMapsTipsRasterDEM)       
* [Overview of setup and configuration options](AdvSetup)     
* [Overview of toolbar actions](AdvToolbarAct)  
       
## Getting Help

* [Frequently Asked Questions](DocFaq)
    * [Configuring and running](DocFaqConfig)
    * [Use of issue templates](DocFaqProjectSite)
    * [Databases and projects](DocFaqData)
    * [Data handling](DocFaqHandling)
    * [Routing](DocFaqRouting)
    * [Maps](DocFaqMaps)
    * [WMS Examples](DocWMSExamples)
    * [WMTS Examples](DocWMTSExamples)
    * [Elevation (DEM) data](DocFaqDEM)
    * [OpenSource, Donation, etc](DocFaqOpenSource)
* [Troubleshooting QMapShack](TroubleShooting)
* [Reporting a bug](ReportBugs)
* [Requesting a feature](RequestFeatures)
* [Making a donation](Donations)

## Developing QMapShack

* [Coding Guideline](DeveloperCodingGuideline)
* [Contribute Code](DeveloperCommitCode)
* [Add translations](DeveloperTranslate)
* [Developing Documentation](DevelopingDocumentation)
    * [Recommendations for editing QMS Wiki pages](AxMaintainAutoPages)
    * [Maintaining the QMS Wiki Index](AxMaintainIndex)
    * [Maintaining TOCs on Wiki pages](AxMaintainPageTOC)
* [Discussion of extended activity system](DocActivityPlanning)    
* [Playground - start your new Wiki page](DocPlayground)
* [How to piss off open source developers](DocPissOffDevelopers)

## Appendix

* [Hotkeys](AxHotkeys) 
* [Main and context menu overview](AxMenuStructure)
* [Complete table of contents](AxAdvToc)
* [Glossary](AxGlossary)
* [Index](AxAdvIndex)
    
- - -
Prev () | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | [Top](#) | (Install QMapShack) [Next](DocGetQMapShack)
