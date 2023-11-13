**Cite:** L.A.Riley, D.Weisshaar, H.L.Crawford et al., *UCGretina GEANT4 simulation of the GRETINA Gamma-Ray Energy Tracking Array*, Nucl. Instr. Meth. A1003, 165305 (2021)

**Contact:** Lew Riley lriley@ursinus.edu

- Install git:

```
    $ sudo apt-get install git
```
- Make a local copy of the repository.

```
    $ cd <directory where you want the code to live>
    $ git clone https://github.com/rileyle/UCGretina
```

- The main branch is geant4.10 (compatible with Geant4.10.07.p03). There is also a geant4.11 branch (tested with Geant4.11.0.p02), which you can access with 

```
$ git checkout geant4.11
```

- Source the bash scripts `<PATH TO GEANT4>/bin/geant4.sh` and `<PATH TO geant4>/share/Geant4-<major version>.<minor version>.<patch>/geant4make/geant4make.sh` provided with your Geant4 installation in order to configure your environment prior to compiling. (The first of these is necessary for running the compiled codes.)

- Compile the codes (only compile the LH Target and Scanning Table versions if you need them):

```
    $ cd ucgretina
    $ make
    $ make AD=1
    $ make LHTARGET=1
    $ make SCANNING=1
    $ make NEUTRONS=1
```

- To update to the latest version on the repository:

```
    $ git pull
```

   ... and then recompile the codes (as above).

Documentation is in the README.md file.
