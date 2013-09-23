This wiki gives information on how to get and install the Soar portion of the Rosie project at the University of Michigan. Installation instructions are targeted towards Ubuntu linux. Installation is all done from the $HOME directory which you can change as desired. Environment variables should be added to ~/.bashrc. You should already have installed everything on the [Installing Perceptual System](https://github.com/InstructoSoar/rosie/wiki/Installing-Perceptual-System) page.

## Navigation  
[Installing Perceptual System](https://github.com/InstructoSoar/rosie/wiki/Installing-Perceptual-System)    
[Installing Rosie](https://github.com/InstructoSoar/rosie/wiki/Installing-Rosie)    
[Running Rosie](https://github.com/InstructoSoar/rosie/wiki/Running-Rosie)
***

# Installation
***
## Soar
Instructions for installing Soar is found [here](http://code.google.com/p/soar/wiki/BuildLinux)
### Necessary Packages
    sudo apt-get install openjdk-6-jdk swig build-essential python-all-dev scons
### Installation
(Note: for now install from the SVS branch)  
  
    svn checkout http://soar.googlecode.com/svn/branches/SVS SoarSuite
    cd SoarSuite
    scons
### Environment Variables
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/SoarSuite/out/
    export SOAR_HOME=$HOME/SoarSuite/out/
### Testing
Change into the SoarSuite/out folder and run `java -jar SoarJavaDebugger.jar` to launch the debugger
***
## SVS
The github page for SVS is [here](https://github.com/jzxu/SVS)
### Installation
    cd $HOME/SoarSuite/Core
    git clone https://github.com/jzxu/SVS.git SVS
    cd SVS
    git checkout -b rosie origin/rosie
    cd ../../
    scons
***
## Rosie
### Environment Variables
    export CLASSPATH=$CLASSPATH:$SOAR_HOME/java/sml.jar:$SOAR_HOME/SoarJavaDebugger.jar
    export CLASSPATH=$CLASSPATH:$HOME/rosie/java/language/lgsoar.jar:$HOME/rosie/java/insoar.jar
### Installation
    git clone https://github.com/InstructoSoar/rosie.git
    cd rosie/java/language
    ant
    cd ../
    ant
### Running Rosie
[Next Page](https://github.com/InstructoSoar/rosie/wiki/Running-Rosie)
    