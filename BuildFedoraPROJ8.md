[Prev](BuildLinuxMintPROJ8) (Linux Mint 20.1) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Create Offline Documentation) [Next](OfflineDocumentation)
- - -

***Table of contents***

* [Compile and build QMapShack with PROJ 8 for Fedora 33](#user-content-compile-and-build-qmapshack-with-proj-8-for-fedora-33)
    * [Install needed packages](#user-content-install-needed-packages)
    * [Install PROJ version 8](#user-content-install-proj-version-8)
    * [Install QUAZIP](#user-content-install-quazip)
    * [Install Routino](#user-content-install-routino)
    * [Install QMapShack](#user-content-install-qmapshack)
    * [Run QMapShack](#user-content-run-qmapshack)
    
* * * * * * * * * * 



# Compile and build QMapShack with PROJ 8 for Fedora 33 

***QMapShack versions beyond version 1.15.2 will use PROJ version 8. This requires some changes in the QMS build procedure. This page is an early release of the description of these changes. The information on this page was contributed by Karl Kasten. It can be used to build current QMS development versions.***


## Install needed packages

1. Run

        sudo dnf upgrade
        sudo dnf groupinstall "Development Tools" "Development Libraries"
        sudo dnf install qt5-linguist qt5-qttools-static qt5-qtwebengine-devel libjpeg-turbo-devel alglib-devel gdal-devel libtiff-devel libsq3-devel qt-creator
        mkdir ~/GPS
        
**Remark:** If the downloaded GDAL version is 3.x, then GDAL depends on PROJ and it must be installed after the installation of PROJ.
    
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
    1. Line 51: set to `libdir=$(prefix)/lib64
`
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

1. Run

        qmapshack


[PROJDownl]:   https://proj.org/download.html       "PROJ download page"
[QuazipDownl]: https://github.com/stachenov/quazip  "Quazip download"

- - -
[Prev](BuildLinuxMintPROJ8) (Linux Mint 20.1) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | [Top](#) | (Create Offline Documentation) [Next](OfflineDocumentation)
