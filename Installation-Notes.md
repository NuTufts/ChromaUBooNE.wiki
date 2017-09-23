As of 9/23/17 on Ubuntu 16.10

## Geant4

* made directory geant4.10.01.p03: `mkdir geant4.10.01.p03`
* moved inside the directory: `cd geant4.10.01.p03`
* downloaded 4.10.1.p03: `wget http://geant4.cern.ch/support/source/geant4.10.01.p03.tar.gz`
* untar: `tar -zxvf geant4.10.01.p03.tar.gz`
* made build dir: `mkdir build`
* made releast dir: `mkdir release`
* moved to persistancy directory in geant4: `cd geant4.10.01.p03/source/persistancy`
* cloned g4dae: `hg clone https://twongjirad@bitbucket.org/simoncblyth/g4dae`
* modified GNUmakefile in persistancy directory
  
      ifdef G4LIB_BUILD_GDML
        SUBDIRS += gdml
        SUBLIBS += G4gdml
        SUBDIRS += g4dae
        SUBLIBS += G4DAE
      endif
* modified CMakeList in persistency. Had to modify g4dae cmakelist extensively to make it work.
* go to `build` directory
* run cmake: 

      cmake -DCMAKE_INSTALL_PREFIX=/home/taritree/software/geant4.10.01.p03/release /home/taritree/software/geant4.10.01.p03/geant4.10.01.p03 -DGEANT4_INSTALL_DATA=ON -DGEANT4_USE_RAYTRACER_X11=ON -Wno-dev -DGEANT4_USE_GDML=ON

* compile: `make -j4`
