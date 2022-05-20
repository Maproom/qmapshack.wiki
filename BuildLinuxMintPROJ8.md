[Prev](BuildUbuntu22-04) (Ubuntu version 22.04) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Fedora 33) [Next](BuildFedoraPROJ8)
- - -

***Table of contents***

* [Compile and build QMapShack with PROJ 8 for Linux Mint 20.1](#user-content-compile-and-build-qmapshack-with-proj-8-for-linux-mint-201)
    * [Install PROJ version 8](#user-content-install-proj-version-8)
    * [Install GDAL](#user-content-install-gdal)
    * [Install QUAZIP](#user-content-install-quazip)
    * [Install QMapShack](#user-content-install-qmapshack)
 

* * * * * * * * * * 


# Compile and build QMapShack with PROJ 8 for Linux Mint 20.1 

***QMapShack versions beyond version 1.15.2 will use PROJ version 8. This requires some changes in the QMS build procedure. This page is an early release of the description of these changes for Linux Mint 20.1. The information on this page was contributed by [anesthesia][anesthesia]. It can be used to build current QMS development versions.***


Basic information about the compilation of QMapShack for Linux Mint can be found [here][CompileMint]. This page describes only the changes required when using PROJ 8.


**Warnings and hints:** 

* GDAL version 3.x now depends on PROJ. Therefore, don't change the described installation sequence of packages.
* If there are older versions of the used libraries on your system, remove them completely first.
* Don't change the advised directory settings.
* Part of a [German description][InstallGerman] of the installation procedure is a template for a shell script which can be used to run all steps.

## Install PROJ version 8

1. Install dependent packages 

        sudo apt install sqlite3 libsqlite3-dev libtiff5-dev libcurl4-gnutls-dev

1. Install PROJ 8
    1. Download the [current release][PROJDownl]
    1. Follow the [CMake installation rules][PROJInst] 


## Install GDAL

1. Download the [current release][GDALDownl]
1. Run

        ./configure --prefix=/usr
        make
        
1. If `checkinstall` is not installed, run

        sudo apt install checkinstall
        
1. Install GDAL into the system

        sudo checkinstall 
        
**Remark:** GDAL version 3.x depends on PROJ (difference to GDAL 2.x!). Therefore, the installation of GDAL must take place after the installation of PROJ.
        
## Install QUAZIP

1. Download the [current release][QuazipDownl]
1. Run

        cmake .              (ignore possible warning about missing Qt5Zlib_DIR)
        make
        sudo make install

## Install QMapShack

1. Change the `ccmake` step described in ["Download and install QMS"][CompileQMS] to

        ccmake ../QMapShack -DCMAKE_INSTALL_PREFIX=/usr
        
1. Leave all other steps unchanged and follow them.        


[CompileMint]: BuildLinuxMint19                                 "Compiling and Building QMapShack on Linux Mint 19.x"
[CompileQMS]:  BuildLinuxMint19#user-content-download-and-install-qmapshack  "Compile QMS"

[anesthesia]:  https://www.naviboard.de/thread/65969-qms-l%C3%A4sst-sich-nicht-mehr-kompilieren/?postID=529911#post529911 "Update to PROJ 8"

[PROJDownl]:   https://proj.org/download.html                   "PROJ download page"
[PROJInst]:    https://proj.org/install.html#cmake              "PROJ installation" 
[GDALDownl]:   https://gdal.org/download.html#current-releases  "GDAL download"
[QuazipDownl]: https://github.com/stachenov/quazip              "Quazip download"

[InstallGerman]: https://altersachse.de/20-linux/qms-kompilieren.php "German installation description"

- - -
[Prev](BuildUbuntu22-04) (Ubuntu version 22.04) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | [Top](#) | (Fedora 33) [Next](BuildFedoraPROJ8)
