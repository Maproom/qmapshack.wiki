[Prev](BuildOSX) (OSX) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Create Offline Documentation) [Next](OfflineDocumentation)
- - -

***Table of contents***

* [AppImages for QMapShack](#user-content-appimages-for-qmapshack)
    * [Install QMapShack ](#user-content-install-qmapshack)
    * [Build AppImage for QMapShack](#user-content-build-appimage-for-qmapshack)

* * * * * * * * * *


# AppImages for QMapShack

## Install QMapShack 

QMapShack AppImages are provided for several Linux versions (Fedora, openSUSE, Ubuntu, ...). Detailed information about the supported versions including download links can be found [here][appimagewiki] and [here][appimageinfo]. Some of the AppImages can be downloaded from the `Assets` sections of the [QMapShack release page][QMSReleases] and from [apprepo.de][apprepo], too. 

[appimageinfo]: https://github.com/kkarsten62/QMapShack.AppImage      "QMS AppImage info"
[appimagewiki]: https://github.com/kkarsten62/QMapShack.AppImage/wiki "QMS AppImage wiki"
[apprepo]:      https://apprepo.de/appimage/qmapshack                 "QMS AppImage"
[QMSReleases]:  https://github.com/Maproom/qmapshack/releases         "QMS AppImages"

## Build AppImage for QMapShack

Recommendations for building a QMS AppImage (for more details compare the links in the previous section):

To be on the safe side, proceed as follows:

* Set up a virtual machine and install, for example, Ubuntu 22.04 on it, so that you don't ruin your current operational environment.
* Install Docker.
* Pull a fork of [AppImage environment][appimageinfo] from Github.
* Experiment with an existing Dockerfile and repeatedly `build` and `run` with Docker.

- - -
[Prev](BuildOSX) (OSX) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | [Top](#) | (Create Offline Documentation) [Next](OfflineDocumentation)
