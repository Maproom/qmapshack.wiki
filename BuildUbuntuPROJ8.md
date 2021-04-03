[Prev](BuildOSX) (OSX) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Linux Mint 20.1) [Next](BuildLinuxMintPROJ8)
- - -

***Table of contents***

* [Compile and build QMapShack with PROJ 8 for Ubuntu](#user-content-compile-and-build-qmapshack-with-proj-8-for-ubuntu)
    * [Update and install needed packages](#user-content-update-and-install-needed-packages)
    * [Install PROJ version 8](#user-content-install-proj-version-8)
    * [Install GDAL](#user-content-install-gdal)
    * [Install QUAZIP](#user-content-install-quazip)
    * [Install Routino](#user-content-install-routino)
    * [Install QMapShack](#user-content-install-qmapshack)   
    * [Run QMapShack](#user-content-run-qmapshack)    

* * * * * * * * * * 


# Compile and build QMapShack with PROJ 8 for Ubuntu 

***QMapShack versions beyond version 1.15.2 will use PROJ version 8. This requires some changes in the QMS build procedure. This page is an early release of the description of these changes. It can be used to build current QMS development versions.***

The approach described on this page was tested with Ubuntu 18.04 and 20.04.

Basic information about the compilation of QMapShack for Ubuntu can be found [here][Ubuntu].

**Warnings and hints:** 

* GDAL version 3.x now depends on PROJ. Therefore, don't change the described installation sequence of packages.
* If there are older versions of the used libraries on your system, remove them completely first.
* Don't change the advised directory settings.

## Update and install needed packages

1. Ensure that Ubuntu packages have the latest versions

        sudo apt update
        sudo apt upgrade
        
    Maybe, a reboot is needed. Then check upgrade again:
        
        sudo apt update
        sudo apt upgrade
    
1. Integrate UbuntuGIS repository to get the latest GIS build packages
    
        sudo add-apt-repository ppa:ubuntugis/ppa
        sudo apt update
        sudo apt upgrade

1. Install needed packages
        
        sudo apt install build-essential subversion git qt5-default qttools5-dev libqt5webkit5-dev qtscript5-dev qttools5-dev-tools libghc-bzlib-dev libgraphics-magick-perl libqt5sql5-mysql qtwebengine5-dev default-libmysqlclient-dev libgdal-dev sqlite3 qtcreator
            
1. Install CMake    
    1. Ubuntu 20.04: 
    
            sudo apt install cmake cmake-curses-gui
        
    1. Ubuntu 18.04: The minimum `cmake` version required to build Quazip is 3.15. If already installed, check the current version with

            cmake --version
        
        If necessary, remove the current version with

            sudo apt remove --purge cmake
            hash -r
    
        Install the latest version using the `snap package`

            sudo snap install cmake --classic
        
## Install PROJ version 8

*Note:* If you encounter linker warnings during the QMapShack compilation process it is advised to use PROJ version 7.2.1. In that case, replace `8.0.0` with `7.2.1` in the following steps and rerun them. For PROJ version 7.2.1 the `CMakeLists.txt` in the PROJ source directory has to be changed to the proper version number: `proj_version(MAJOR 7 MINOR 2 PATCH 1)`.

1. Assume, that the [current PROJ release][PROJDownl] is 8.0.0 (otherwise change the version number in the following lines!)

1. Download

        mkdir ~/GPS
        cd ~/GPS
        wget https://download.osgeo.org/proj/proj-8.0.0.tar.gz
        tar xzvf proj-8.0.0.tar.gz

        cd proj-8.0.0
        
1. Build and install
        
        mkdir build
        cd build
    
        ccmake .. -DCMAKE_INSTALL_PREFIX=/usr

    If the `ccmake` run stops, press `c` (maybe, several times) and then `g`.
    
        cmake --build . -j2
        sudo cmake --build . --target install

*Note:* The parameter `j2` defines the number of simultaneously running jobs when building the code. You can increase this parameter to the value of the optimal compilation speed depending on your CPU (`-j3, -j4`, ...).        
        
        
## Install GDAL

*Note:* Please be patient. The building process will take some time. Depending on your hardware settings it may take 1-2 hours.

1. Download

        cd ~/GPS
        wget https://github.com/OSGeo/gdal/releases/download/v3.2.2/gdal-3.2.2.tar.gz
        tar xvzf gdal-3.2.2.tar.gz
        cd gdal-3.2.2
        
1. Build and install

        ./configure --prefix=/usr
        make -j2
        sudo make install


## Install QUAZIP

1. Assume, that the [current QUAZIP release][QuazipDownl] is 1.1  (otherwise change the version number in the following lines!)
1. Download

        cd ~/GPS
        wget https://github.com/stachenov/quazip/archive/refs/tags/v1.1.tar.gz
        tar xvzf v1.1.tar.gz

        cd quazip-1.1
        mkdir build
        cd build
    
1. Build and install
    
        ccmake .. -DCMAKE_INSTALL_PREFIX=/usr

    If the `ccmake` run stops, press `c` (maybe, several times) and then `g`. 

        cmake --build . -j2
        sudo cmake --build . --target install

## Install Routino

1. Download

        cd ~/GPS
        svn co http://routino.org/svn/trunk routino
        cd routino
        
1. Edit `Makefile.conf`:
    1. Line 48: set to `prefix=/usr`

1. Build and install

        make -j2
        sudo make install
    
## Install QMapShack

1. Download

        cd ~/GPS
        git clone https://github.com/Maproom/qmapshack.git QMapShack
        mkdir build_QMapShack
        cd build_QMapShack
        
1. Build and install
        
        ccmake ../QMapShack -DCMAKE_INSTALL_PREFIX=/usr

    If the `ccmake` run stops, press `c` (maybe, several times) and then `g`.
            
        make -j2
        sudo make install

## Run QMapShack

        qmapshack


[Ubuntu]:      Ubuntu-HowTo                         "Ubuntu build process"
[PROJDownl]:   https://proj.org/download.html       "PROJ download page"
[QuazipDownl]: https://github.com/stachenov/quazip  "Quazip download"

- - -
[Prev](BuildOSX) (OSX) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | [Top](#) | (Linux Mint 20.1) [Next](BuildLinuxMintPROJ8)
