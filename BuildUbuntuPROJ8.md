[Prev](BuildOSX) (OSX) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Linux Mint 20.1) [Next](BuildLinuxMintPROJ8)
- - -

***Table of contents***

* [Compile and build QMapShack with PROJ 8 for Ubuntu](#user-content-compile-and-build-qmapshack-with-proj-8-for-ubuntu)
    * [Install needed packages](#user-content-install-needed-packages)
    * [Install GDAL](#user-content-install-gdal)
    * [Install PROJ version 8](#user-content-install-proj-version-8)
    * [Install QUAZIP](#user-content-install-quazip)
    * [Install Routino](#user-content-install-routino)
    * [Install QMapShack](#user-content-install-qmapshack)   
    * [Run QMapShack](#user-content-run-qmapshack)    

* * * * * * * * * * 


# Compile and build QMapShack with PROJ 8 for Ubuntu 

***QMapShack versions beyond version 1.15.2 will use PROJ version 8. This requires some changes in the QMS build procedure. This page is an early release of the description of these changes. The information on this page was contributed by Karl Kasten. It can be used to build current QMS development versions.***

The approach described on this page was tested with Ubuntu 18.04 and 20.04.

Basic information about the compilation of QMapShack for Ubuntu can be found [here][Ubuntu].

## Install needed packages

1. Run
        sudo apt upgrade
        sudo apt install build-essential subversion git qt5-default qttools5-dev libqt5webkit5-dev qtscript5-dev qttools5-dev-tools libghc-bzlib-dev libgraphics-magick-perl libquazip5-dev libqt5sql5-mysql qtwebengine5-dev default-libmysqlclient-dev libgdal-dev sqlite3 qtcreator

        mkdir ~/GPS
        
    **Remark:** If the downloaded GDAL version is 3.x, then GDAL depends on PROJ and it must be installed after the installation of PROJ.
        
1. Ubuntu 20.04: to install `cmake` run

        sudo apt install cmake cmake-curses-gui
        
1. Ubuntu 18.04: The minimum `cmake` version required to build Quazip cmake minimum version is 3.15. Check the current version with

        cmake --version
        
    If necessary, remove the current version with

        sudo apt remove --purge cmake
        hash -r
    
    Install the latest version with the `snap package

        sudo snap install cmake --classic
        `
        
## Install GDAL

1. Ubuntu 20.04: run

        sudo apt install gdal-bin

1. Ubuntu 18.04:

    Starting with version 1.15.0 QMapShack requires GDAL version 2.3 or newer. To check the installed GDAL version run
    
        gdalinfo --version
    
    If necessary, an installation or update of the GDAL version can be done as follows
    
        sudo add-apt-repository ppa:ubuntugis/ppa
        sudo apt update
        sudo apt upgrade
        sudo apt install gdal-bin
        gdalinfo --version

## Install PROJ version 8

1. Assume, that the [current PROJ release][PROJDownl] is 8.0.0 (otherwise change the version number in the following lines!)
1. Run

        cd ~/GPS
        wget https://download.osgeo.org/proj/proj-8.0.0.tar.gz
        tar xzvf proj-8.0.0.tar.gz

        cd proj-8.0.0
        mkdir build
        cd build
    
        ccmake ../QMapShack -DCMAKE_INSTALL_PREFIX=/usr

1. If the `ccmake` run stops, press `c` (maybe, several times) and then `g`.
    
        cmake ..
        cmake --build . -j2
        sudo cmake --build . --target install

*Note:* The parameter `j2` defines the number of simultaneously running jobs when building the code. You can increase this parameter to the value of the optimal compilation speed depending on your CPU (`-j3, -j4`, ...).        

## Install QUAZIP

1. Assume, that the [current QUAZIP release][QuazipDownl] is 1.1  (otherwise change the version number in the following lines!)
1. Run

        cd ~/GPS
        wget https://github.com/stachenov/quazip/archive/refs/tags/v1.1.tar.gz
        tar xvzf v1.1.tar.gz

        cd quazip-1.1
        mkdir build
        cd build
    
        ccmake ../QMapShack -DCMAKE_INSTALL_PREFIX=/usr

1. If the `ccmake` run stops, press `c` (maybe, several times) and then `g`.
1. Run    

        cmake ..
        cmake --build . -j2
        sudo cmake --build . --target install

## Install Routino

1. Edit `Makefile.conf`:
    1. Line 48: set to `prefix=/usr`

1. Run

        cd ~/GPS
        svn co http://routino.org/svn/trunk routino
        cd routino
        make -j2
        sudo make install
    
## Install QMapShack

1. Run

        cd ~/GPS
        git clone https://github.com/Maproom/qmapshack.git QMapShack
        mkdir build_QMapShack
        cd build_QMapShack
        
        ccmake ../QMapShack -DCMAKE_INSTALL_PREFIX=/usr

1. If the `ccmake` run stops, press `c` (maybe, several times) and then `g`.
1. Run
            
        cmake ../QMapShack
        make -j2
        sudo make install

## Run QMapShack

        qmapshack


[Ubuntu]:      Ubuntu-HowTo                         "Ubuntu build process"
[PROJDownl]:   https://proj.org/download.html       "PROJ download page"
[QuazipDownl]: https://github.com/stachenov/quazip  "Quazip download"

- - -
[Prev](BuildOSX) (OSX) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | [Top](#) | (Linux Mint 20.1) [Next](BuildLinuxMintPROJ8)
